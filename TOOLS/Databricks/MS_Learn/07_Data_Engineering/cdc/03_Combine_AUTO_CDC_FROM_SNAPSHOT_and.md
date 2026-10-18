---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/cdc/03_Combine_AUTO_CDC_FROM_SNAPSHOT_and"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# The AUTO CDC APIs: Simplify change data capture with pipelines - Combine AUTO CDC FROM SNAPSHOT and AUTO CDC

[← How AUTO CDC FROM SNAPSHOT works](<02_How_AUTO_CDC_FROM_SNAPSHOT_works.md>) · [AUTO CDC examples →](<04_AUTO_CDC_examples.md>) · section 3/7 of [The AUTO CDC APIs: Simplify change data capture with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Implement change data capture in Lakeflow pipelines with AUTO CDC and AUTO CDC FROM SNAPSHOT to build SCD Type 1 and 2 tables from change feeds or snapshots.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc](https://learn.microsoft.com/en-us/azure/databricks/ldp/cdc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The snapshot version and the CDC sequencing column form one ordering domain. A CDC event newer than the latest snapshot takes precedence over the snapshot. A newer snapshot takes precedence over older CDC events and treats keys that are absent from the snapshot as deleted at the snapshot version. Newer CDC events can preserve or restore those keys.

A unified target must meet the following requirements:

- The target uses SCD Type 1.
- The target has exactly one `AUTO CDC FROM SNAPSHOT` flow and one or more `AUTO CDC` flows.
- Each `AUTO CDC` flow has a unique name.
- All flows use the same number of keys in the same order. Snapshot-flow key names are compared case-insensitively with `AUTO CDC` key names. Multiple `AUTO CDC` flows must use identical key names and casing.
- The snapshot version and each CDC sequencing column have exactly the same data type.
- The `AUTO CDC FROM SNAPSHOT` flow does not define expectations.
- The `AUTO CDC` flows do not use `IGNORE NULL UPDATES` or its column-list variants.
- The pipeline uses triggered mode.
- If you add an `AUTO CDC` flow to an existing `AUTO CDC FROM SNAPSHOT` target, the target must not contain user columns whose names conflict with reserved `AUTO CDC` system columns.

Both `AUTO CDC` and `AUTO CDC FROM SNAPSHOT` flows can use the Python or SQL pipeline interface. You can mix SQL and Python flows in the same target.

Use `once=True` in Python or `ONCE` in SQL on the `AUTO CDC FROM SNAPSHOT` flow to backfill a snapshot one time while the `AUTO CDC` flows continue to process new events on subsequent updates. A full refresh of the target re-runs the one-time snapshot flow. For a complete example, see [Add a backfill to an AUTO CDC SCD Type 1 table](<../flows_backfill/_index.md>).

This pattern does not support SCD Type 2 or bitemporal targets.

## Use multiple columns for sequencing

To sequence by multiple columns (for example, a timestamp and an ID to break ties), use a `STRUCT` to combine them. The API orders by the first field first, and in the event of a tie, considers the second field, and so on.

### SQL

```sql
SEQUENCE BY STRUCT(timestamp_col, id_col)
```

### Python

```python
sequence_by = struct("timestamp_col", "id_col")
```
