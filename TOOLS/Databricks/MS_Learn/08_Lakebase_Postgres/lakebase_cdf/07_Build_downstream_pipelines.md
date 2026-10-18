---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakebase_cdf/07_Build_downstream_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Change Data Feed - Build downstream pipelines

[← Destination table schema](<06_Destination_table_schema.md>) · [Data type mapping →](<08_Data_type_mapping.md>) · section 7/9 of [Lakebase Change Data Feed](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Store row-level changes from your Lakebase Postgres tables as Unity Catalog managed Delta tables with Lakebase Change Data Feed (CDF)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakebase-cdf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase CDF is designed for downstream pipelines that react to operational changes. The patterns below show three ways to consume the feed, ordered from simplest to most flexible.

**Example scenario.** An ecommerce app records orders in a Postgres `orders` table, each row carrying an `item_id` and `quantity`. The logistics team needs live inventory levels. With CDF, every change to `orders` is stored in the `lb_orders_history` Delta table in Unity Catalog. Downstream pipelines read that change feed and update an `inventory_levels` table whenever an order is placed, edited, or canceled.

### Compute current inventory with a materialized view

One pattern is a SQL [materialized view](<../../09_Data_warehousing/materialized/_index.md>) over the history table. The MV refreshes incrementally as new change events arrive, and downstream consumers query it like any other table.

```sql
CREATE MATERIALIZED VIEW inventory_levels AS
SELECT
  item_id,
  SUM(
    CASE
      -- New orders (and the "new half" of updates) decrement inventory
      WHEN _pg_change_type IN ('insert', 'update_postimage') THEN -quantity
      -- Cancellations (and the "old half" of updates) restore inventory
      WHEN _pg_change_type IN ('delete', 'update_preimage') THEN quantity
      ELSE 0
    END
  ) AS current_inventory,
  MAX(_timestamp) AS last_transaction_ts,
  MAX(_pg_lsn) AS last_lsn
FROM lb_orders_history
GROUP BY item_id;
```

The two rows produced for every update cancel each other except for the net change, so the running sum stays correct as orders are edited.

### Stream changes with Spark Declarative Pipelines

For a structured medallion architecture, use [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) to declare bronze, silver, and gold tables. Lakeflow pipelines run them as a connected pipeline with checkpoints and dependency management handled for you.

```python
import dlt
from pyspark.sql import functions as F

@dlt.table
def inventory_adjustments():
    return (
        spark.readStream.table("<catalog>.<schema>.lb_orders_history")
        .withColumn(
            "delta",
            F.when(F.col("_pg_change_type").isin("insert", "update_postimage"), -F.col("quantity"))
             .when(F.col("_pg_change_type").isin("delete", "update_preimage"), F.col("quantity"))
             .otherwise(0),
        )
        .select("item_id", "delta", "_timestamp")
    )

@dlt.expect_or_drop("non_negative_stock", "on_hand >= 0")
@dlt.table
def inventory_levels():
    return (
        spark.read.table("LIVE.inventory_adjustments")
        .groupBy("item_id")
        .agg(F.sum("delta").alias("on_hand"))
    )
```

`inventory_adjustments` reads `lb_orders_history` incrementally with `readStream` and produces a per-event delta. `inventory_levels` aggregates by `item_id` to compute current stock. The expectation drops rows that would push stock negative, signaling a bug upstream.

For a full end-to-end walkthrough, see [Tutorial: Build an ETL pipeline using change data capture](<../../07_Data_Engineering/tutorial_pipelines/_index.md>).

### Custom processing with Spark Structured Streaming

When you need full control — for example, custom merges, side effects, or multiple sinks — read the history table directly with Spark Structured Streaming and use [`foreachBatch`](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/foreach) to write to your destination.

```python
from pyspark.sql import functions as F
from delta.tables import DeltaTable

def update_inventory(batch_df, batch_id):
    deltas = (
        batch_df
        .withColumn(
            "delta",
            F.when(F.col("_pg_change_type").isin("insert", "update_postimage"), -F.col("quantity"))
             .when(F.col("_pg_change_type").isin("delete", "update_preimage"), F.col("quantity"))
             .otherwise(0),
        )
        .groupBy("item_id")
        .agg(F.sum("delta").alias("delta"))
    )

    target = DeltaTable.forName(spark, "<catalog>.<schema>.inventory_levels")
    (target.alias("t")
        .merge(deltas.alias("s"), "t.item_id = s.item_id")
        .whenMatchedUpdate(set={"on_hand": F.expr("t.on_hand + s.delta")})
        .whenNotMatchedInsert(values={"item_id": "s.item_id", "on_hand": "s.delta"})
        .execute())

(spark.readStream.table("<catalog>.<schema>.lb_orders_history")
    .writeStream
    .foreachBatch(update_inventory)
    .option("checkpointLocation", "/Volumes/<catalog>/<schema>/checkpoints/inventory_levels")
    .start())
```

Each microbatch aggregates the change events by `item_id` and merges the net deltas into `inventory_levels`.

**Incremental by design.** Each `lb_<table_name>_history` table is an append-only Delta table. Every source change is recorded as a new row with `_pg_change_type` marking the operation. Databricks SQL [materialized views](<../../09_Data_warehousing/materialized/_index.md>), Lakeflow pipelines flows, and Spark Structured Streaming jobs all process new rows incrementally from the Delta transaction log, so downstream pipelines only do work proportional to what changed. You do not need to enable [Delta Change Data Feed](<../../21_Tables/change_data_feed/_index.md>) on the history table because change semantics are already encoded in the row data.
