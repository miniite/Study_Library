---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flows_backfill/02_Add_a_backfill_to_an_AUTO_CDC_SCD"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Backfilling historical data with pipelines - Add a backfill to an AUTO CDC SCD Type 1 table

[← Considerations when backfilling historical data into a streaming table + Example: Add a backfill to an existing pipeline](<01_Considerations_when_backfilling_hi.md>) · [Example: Backfill an SCD target during a migration →](<03_Example_Backfill_an_SCD_target_dur.md>) · section 2/3 of [Backfilling historical data with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Backfill historical data into streaming tables in Lakeflow pipelines without disrupting ongoing processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill](https://learn.microsoft.com/en-us/azure/databricks/ldp/flows-backfill); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use a one-time `AUTO CDC FROM SNAPSHOT` flow to add an authoritative snapshot to an SCD Type 1 target that also receives an ongoing change data capture (CDC) feed. The snapshot version and the CDC sequencing column form one ordering domain. A newer CDC event takes precedence over an older snapshot, while a newer snapshot takes precedence over an older CDC event.

### Requirements

Before you add the backfill, make sure the flows meet the following requirements:

- The target uses SCD Type 1.
- The target has exactly one `AUTO CDC FROM SNAPSHOT` flow and one or more uniquely named `AUTO CDC` flows.
- All flows use the same number of keys in the same order. Snapshot-flow key names are compared case-insensitively with `AUTO CDC` key names. Multiple `AUTO CDC` flows must use identical key names and casing.
- The snapshot version and each CDC sequencing column have exactly the same data type.
- The `AUTO CDC FROM SNAPSHOT` flow does not define expectations.
- The `AUTO CDC` flows do not use `IGNORE NULL UPDATES`. In Python, do not set `ignore_null_updates`, `ignore_null_updates_column_list`, or `ignore_null_updates_except_column_list`.
- The pipeline uses triggered mode. This pattern does not support continuous pipelines.

Both flow types can use the SQL or Python pipeline interface. You can mix SQL and Python flows in the same target.

The snapshot must represent the complete state of the source at its version. If a target key is absent from the snapshot, `AUTO CDC FROM SNAPSHOT` treats the absence as a delete at the snapshot version. A CDC event with a newer version preserves or restores the key.

### Add the backfill

To add a one-time snapshot backfill and continue processing CDC events, use the following steps:

1. Keep the existing target table and its ongoing `AUTO CDC` flows in the pipeline definition.
2. Define the authoritative snapshot and its version. For a Python callback, the first invocation must return a snapshot and version. Return `None` only after at least one snapshot has been processed.
3. Add one `AUTO CDC FROM SNAPSHOT` flow with `once=True` in Python or `ONCE` in SQL. For a SQL backfill into an existing target, include a `WITH VERSION` query. A SQL snapshot flow without `WITH VERSION` supports only an initial load into an empty target.
4. Run a triggered pipeline update to process the backfill and ongoing CDC events.

The following example starts with an existing Python pipeline that incrementally processes changes from `customers_cdc`. Assume that you have already run this pipeline and populated the `customers` target:

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col, expr

@dp.view
def customers_cdc():
    return (
        spark.readStream.table("main.bronze.customers_cdc")
        .withColumn("change_timestamp", col("change_timestamp").cast("timestamp"))
    )

dp.create_streaming_table("customers")

dp.create_auto_cdc_flow(
    name="customers_incremental_cdc",
    target="customers",
    source="customers_cdc",
    keys=["customer_id"],
    sequence_by=col("change_timestamp"),
    apply_as_deletes=expr("operation = 'DELETE'"),
    except_column_list=["operation", "change_timestamp"],
    stored_as_scd_type=1,
)
```

To backfill that existing target with the state of `customers_snapshot` as of January 1, 2025, add the following code to the same pipeline definition. Keep the existing target table and `AUTO CDC` flow:

```python
from datetime import datetime, timezone
from typing import Optional, Tuple

from pyspark.sql import DataFrame

backfill_version = datetime(2025, 1, 1, tzinfo=timezone.utc)

def backfill_snapshot_and_version(
    latest_snapshot_version: Optional[datetime],
) -> Optional[Tuple[DataFrame, datetime]]:
    if latest_snapshot_version is None:
        return (spark.read.table("main.legacy.customers_snapshot"), backfill_version)
    return None

dp.create_auto_cdc_from_snapshot_flow(
    target="customers",
    source=backfill_snapshot_and_version,
    keys=["customer_id"],
    stored_as_scd_type=1,
    once=True,
)
```

The callback must return a snapshot and version on its first invocation. If it returns `None` before any snapshot is processed, the pipeline update fails. After the snapshot is processed, returning `None` signals that no additional snapshots are available.

The snapshot version is a Python `datetime`, which corresponds to the Spark SQL `TIMESTAMP` type. The existing `AUTO CDC` flow casts `change_timestamp` to `TIMESTAMP` so that the two sequencing types match exactly. The example uses Python for both flows, but you can define either flow in SQL and mix SQL and Python flows in the same target. For SQL syntax, including the required `WITH VERSION` query for a non-empty target, see [CREATE FLOW (pipelines)](<../ldp_sql_ref_create_flow/_index.md>).

After the snapshot flow commits successfully, subsequent incremental updates skip it while the `AUTO CDC` flow continues to process new events.

Important

A full refresh of the target re-runs the one-time snapshot flow. Keep the snapshot available and ensure it still represents the intended state before you perform a full refresh.

This unified backfill pattern does not support SCD Type 2 or bitemporal targets.
