---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/database_replication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/database-replication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Replicate an external RDBMS table using AUTO CDC

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/database-replication)

<!-- explainer:start -->
> **From Microsoft Learn** - Replicate an external RDBMS table with AUTO CDC in Lakeflow pipelines: a `ONCE` flow loads the initial snapshot, then a change flow applies ongoing updates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/database-replication](https://learn.microsoft.com/en-us/azure/databricks/ldp/database-replication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can replicate a table from an external relational database management system (RDBMS) into Azure Databricks using `AUTO CDC`, the change data capture (CDC) API in pipelines. This guide covers:

- Common patterns for setting up the sources.
- How to perform a one-time full copy of the existing data using a `once` flow.
- How to continuously ingest new changes using a `change` flow.

This pattern is ideal for building slowly changing dimension (SCD) tables or keeping a target table in sync with an external system of record.

This guide represents the initial snapshot as change events and processes it with a one-time `AUTO CDC` flow. For an SCD Type 1 target, you can instead process an authoritative snapshot with a one-time `AUTO CDC FROM SNAPSHOT` flow and continue processing a CDC feed with `AUTO CDC`. See [Add a backfill to an AUTO CDC SCD Type 1 table](<flows_backfill/_index.md>).

## Prerequisites

This guide assumes that you have access to the following datasets from your source:

- A full snapshot of the source table in cloud storage. This dataset is used for the initial load.
- A continuous change feed, populated into the same cloud storage location (for example, using Debezium, Kafka, or log-based CDC). This feed is the input for the ongoing `AUTO CDC` process.

## Set up source views

First, define two source views to populate the `rdbms_orders` target table from a cloud storage path `orders_snapshot_path`. Both are built as streaming views over raw data in cloud storage. Using views provides higher efficiency because the data doesn’t have to be written before used in the `AUTO CDC` process.

- The first source view is a full snapshot (`full_orders_snapshot`)
- The second is a continuous change feed (`rdbms_orders_change_feed`).

The examples in this guide use cloud storage as the source, but you can use any source supported by streaming tables.

### `full_orders_snapshot()`

This step creates a pipeline with a view that reads the initial full snapshot of the orders data.

#### Python

The following Python example:

- Uses `spark.readStream` with Auto Loader (`format("cloudFiles")`)
- Reads JSON files from a directory defined by `orders_snapshot_path`
- Sets `includeExistingFiles` to `true` to ensure historical data already present in the path is processed
- Sets `inferColumnTypes` to `true` to infer the schema automatically
- Returns all columns with `.select("\*")`

```python
@dp.view()
def full_orders_snapshot():
    return (
        spark.readStream
        .format("cloudFiles")
        .option("cloudFiles.format", "json")
        .option("cloudFiles.includeExistingFiles", "true")
        .option("cloudFiles.inferColumnTypes", "true")
        .load(orders_snapshot_path)
        .select("*")
    )
```

#### SQL

The following SQL example passes the same options as named arguments to `read_files`. `orders_snapshot_path` should be available as a SQL variable (for example, defined using pipeline parameters or manually interpolated).

```sql
CREATE OR REPLACE TEMPORARY VIEW full_orders_snapshot
AS SELECT *
FROM STREAM read_files("${orders_snapshot_path}",
  format => "json",
  includeExistingFiles => "true",
  inferColumnTypes => "true"
);
```

### `rdbms_orders_change_feed()`

This step creates a second view that reads incremental change data (for example, from CDC logs or change tables). It reads from `orders_cdc_path` and assumes that CDC-style JSON files are dropped into this path regularly.

#### Python

```python
@dp.view()
def rdbms_orders_change_feed():
  return (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .option("cloudFiles.includeExistingFiles", "true")
    .option("cloudFiles.inferColumnTypes", "true")
    .load(orders_cdc_path)
  )
```

#### SQL

In the following SQL example, `${orders_cdc_path}` is a variable and can be interpolated by setting a value in your pipeline settings or explicitly setting a variable in your code.

```sql
CREATE OR REPLACE TEMPORARY VIEW rdbms_orders_change_feed
AS SELECT *
FROM STREAM read_files("${orders_cdc_path}",
  format => "json",
  includeExistingFiles => "true",
  inferColumnTypes => "true"
);
```

## Initial hydration (once flow)

Now that the sources are set up, `AUTO CDC` logic merges both sources into a target streaming table. First, use a one-time `AUTO CDC` flow with `ONCE=TRUE` to copy the full contents of the RDBMS table into a streaming table. This prepares the target table with historical data without replaying it in future updates.

### Python

```python
from pyspark import pipelines as dp

# Step 1: Create the target streaming table

dp.create_streaming_table("rdbms_orders")

# Step 2: Once Flow — Load initial snapshot of full RDBMS table

dp.create_auto_cdc_flow(
  flow_name = "initial_load_orders",
  once = True,  # one-time load
  target = "rdbms_orders",
  source = "full_orders_snapshot",  # e.g., ingested from JDBC into bronze
  keys = ["order_id"],
  sequence_by = "timestamp",
  stored_as_scd_type = "1"
)
```

### SQL

```sql
-- Step 1: Create the target streaming table
CREATE OR REFRESH STREAMING TABLE rdbms_orders;

-- Step 2: Once Flow for initial snapshot
CREATE FLOW rdbms_orders_hydrate
AS AUTO CDC ONCE INTO rdbms_orders
FROM stream(full_orders_snapshot)
KEYS (order_id)
SEQUENCE BY timestamp
STORED AS SCD TYPE 1;
```

The `once` flow only runs one time. New files that are added to `full_orders_snapshot` after pipeline creation are ignored.

Important

Performing a full refresh on the `rdbms_orders` streaming table re-runs the `once` flow. If the initial snapshot data in cloud storage has been removed, this results in data loss.

## Continuous change feed (change flow)

After the initial snapshot load, use another `AUTO CDC` flow to continuously ingest changes from the RDBMS’s CDC feed. This keeps your `rdbms_orders` table up to date with inserts, updates, and deletes.

### Python

```python
from pyspark import pipelines as dp

# Step 3: Change Flow — Ingest ongoing CDC stream from source system

dp.create_auto_cdc_flow(
flow_name = "orders_incremental_cdc",
target = "rdbms_orders",
source = "rdbms_orders_change_feed", # e.g., ingested from Kafka or Debezium
keys = ["order_id"],
sequence_by = "timestamp",
stored_as_scd_type = "1"
)
```

### SQL

```sql
-- Step 3: Continuous CDC ingestion
CREATE FLOW rdbms_orders_continuous
AS AUTO CDC INTO rdbms_orders
FROM stream(rdbms_orders_change_feed)
KEYS (order_id)
SEQUENCE BY timestamp
STORED AS SCD TYPE 1;
```

## Considerations

| Backfill idempotency | A `once` flow only re-runs when the target table is fully refreshed. |
| --- | --- |
| Multiple flows | You can use multiple change flows to merge in corrections, late-arriving data, or alternative feeds, but all must share a schema and keys. |
| Full refresh | A full refresh on the `rdbms_orders` streaming table re-runs the `once` flow. This can lead to data loss if the initial cloud storage location has pruned away the initial snapshot data. |
| Flow execution order | The order of flow execution doesn’t matter. The end result is the same. |

## Additional resources

- [Backfilling historical data with pipelines](<flows_backfill/_index.md>)
- Fully-managed [SQL Server connector](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/sql-server-source-setup) in Lakeflow Connect
