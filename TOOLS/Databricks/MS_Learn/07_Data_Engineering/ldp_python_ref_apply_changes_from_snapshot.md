---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp_python_ref_apply_changes_from_snapshot"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes-from-snapshot"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# create_auto_cdc_from_snapshot_flow

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes-from-snapshot)

<!-- explainer:start -->
> **From Microsoft Learn** - Process CDC data from database snapshots into a streaming table in Lakeflow pipelines with the `create_auto_cdc_from_snapshot_flow()` Python function.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes-from-snapshot](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/ldp-python-ref-apply-changes-from-snapshot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `create_auto_cdc_from_snapshot_flow` function creates a flow that uses Lakeflow pipelines change data capture (CDC) functionality to process source data from database snapshots. See [How AUTO CDC FROM SNAPSHOT works](<cdc/_index.md>).

Note

This function replaces the previous function `apply_changes_from_snapshot()`. The two functions have the same signature. Databricks recommends updating to use the new name.

Important

You must have a target streaming table for this operation. To create the required target table, you can use the [create\_streaming\_table()](<ldp_python_ref_streaming_table.md>) function.

## Syntax

```python
from pyspark import pipelines as dp

dp.create_auto_cdc_from_snapshot_flow(
  target = "<target-table>",
  source = Any,
  keys = ["key1", "key2", "keyN"],
  stored_as_scd_type = "1",
  track_history_column_list = None,
  track_history_except_column_list = None,
  once = False
)
```

Note

For `AUTO CDC FROM SNAPSHOT` processing, the default behavior is to insert a new row when a matching record with the same key(s) does not exist in the target. If a matching record does exist, it is updated only if any of the values in the row have changed. Rows with keys present in the target but no longer present in the source are deleted.

To learn more about CDC processing with snapshots, see [The AUTO CDC APIs: Simplify change data capture with pipelines](<cdc/_index.md>). For examples of using the `create_auto_cdc_from_snapshot_flow()` function, see the [periodic snapshot ingestion](<cdc/_index.md>), [historical snapshot ingestion](<cdc/_index.md>), and [SCD Type 1 backfill](<flows_backfill/_index.md>) examples.

## Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| `target` | `str` | Required. The name of the table to be updated. You can use the [create\_streaming\_table()](<ldp_python_ref_streaming_table.md>) function to create the target table before executing the `create_auto_cdc_from_snapshot_flow()` function. |
| `source` | `str` or `lambda function` | Required. Either the name of a table or view to snapshot periodically or a Python lambda function that returns the snapshot DataFrame to be processed and the snapshot version. See [Implement the `source` argument](#snapshot-version-type). |
| `keys` | `list` | Required. The column or combination of columns that uniquely identify a row in the source data. This is used to identify which CDC events apply to specific records in the target table. You can specify either:   - A list of strings: `["userId", "orderId"]` - A list of Spark SQL `col()` functions: `[col("userId"), col("orderId"]`.   Arguments to `col()` functions cannot include qualifiers. For example, you can use `col(userId)`, but you cannot use `col(source.userId)`. |
| `stored_as_scd_type` | `str` or `int` | Whether to store records as SCD type 1 or SCD type 2. Set to `1` for SCD type 1 or `2` for SCD type 2. The default is SCD type 1. |
| `track_history_column_list` or `track_history_except_column_list` | `list` | A subset of output columns to be tracked for history in the target table. Use `track_history_column_list` to specify the complete list of columns to be tracked. Use `track_history_except_column_list` to specify the columns to be excluded from tracking. You can declare either value as a list of strings or as Spark SQL `col()` functions:   - `track_history_column_list = ["userId", "name", "city"]` - `track_history_column_list = [col("userId"), col("name"), col("city")]` - `track_history_except_column_list = ["operation", "sequenceNum"]` - `track_history_except_column_list = [col("operation"), col("sequenceNum")`   Arguments to `col()` functions cannot include qualifiers. For example, you can use `col(userId)`, but you cannot use `col(source.userId)`. The default is to include all columns in the target table when no `track_history_column_list` or `track_history_except_column_list` argument is passed to the function. |
| `once` | `bool` | Whether to run the snapshot flow only one time. When `True`, the flow is skipped during subsequent incremental updates after it commits successfully. A full refresh of the target re-runs the flow. Use this option for a one-time snapshot load or backfill. The default is `False`. |

## Notes

For SCD Type 1 targets in triggered pipelines, one `create_auto_cdc_from_snapshot_flow()` flow can share a target with one or more `AUTO CDC` flows defined in Python or SQL. The following requirements apply:

- Give each `AUTO CDC` flow a unique name.
- Use the same number of keys in the same order for all flows. Snapshot-flow key names are compared case-insensitively with `AUTO CDC` key names. Multiple `AUTO CDC` flows must use identical key names and casing.
- Use exactly the same data type for the snapshot version and the sequencing column of each `AUTO CDC` flow.
- Do not define expectations on the `AUTO CDC FROM SNAPSHOT` flow.
- Do not use `IGNORE NULL UPDATES`. In Python, do not set `ignore_null_updates`, `ignore_null_updates_column_list`, or `ignore_null_updates_except_column_list` on the `create_auto_cdc_flow()` flows.
- If you add an `AUTO CDC` flow to an existing `AUTO CDC FROM SNAPSHOT` target, the target must not contain user columns whose names conflict with reserved `AUTO CDC` system columns.
- Do not use this pattern for SCD Type 2 or bitemporal targets.

For an example, see [Add a backfill to an AUTO CDC SCD Type 1 table](<flows_backfill/_index.md>).

### Implement the `source` argument

The `create_auto_cdc_from_snapshot_flow()` function includes the `source` argument. For processing historical snapshots, the `source` argument is expected to be a Python lambda function that returns two values to the `create_auto_cdc_from_snapshot_flow()` function: a Python DataFrame containing the snapshot data to be processed and a snapshot version.

The first invocation of the function must return a snapshot DataFrame and version. If the first invocation returns `None`, the pipeline update fails. After at least one snapshot is processed, return `None` to indicate that no additional snapshots are available.

The following is the signature of the lambda function:

```python
lambda Any => Optional[(DataFrame, Any)]
```

- The argument to the lambda function is the most recently processed snapshot version.
- The return value of the lambda function is `None` or a tuple of two values: The first value of the tuple is a DataFrame containing the snapshot to be processed. The second value of the tuple is the snapshot version that represents the logical order of the snapshot.

An example that implements and calls the lambda function:

```python
def next_snapshot_and_version(latest_snapshot_version: Optional[int]) -> Tuple[DataFrame, Optional[int]]:
 if latest_snapshot_version is None:
   return (spark.read.load("filename.csv"), 1)
 else:
   return None

create_auto_cdc_from_snapshot_flow(
  # ...
  source = next_snapshot_and_version,
  # ...
)
```

The Lakeflow pipelines runtime performs the following steps each time the pipeline that contains the `create_auto_cdc_from_snapshot_flow()` function is triggered:

1. Runs the `next_snapshot_and_version` function to load the next snapshot DataFrame and the corresponding snapshot version.
2. If the first invocation returns no DataFrame, the update fails. If a later invocation returns no DataFrame, the run terminates and the pipeline update is marked as complete.
3. Detects the changes in the new snapshot and incrementally applies them to the target table.
4. Returns to step #1 to load the next snapshot and its version.
