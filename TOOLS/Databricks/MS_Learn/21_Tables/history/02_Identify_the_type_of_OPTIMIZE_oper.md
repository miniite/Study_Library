---
id: "TOOLS/Databricks/MS_Learn/21_Tables/history/02_Identify_the_type_of_OPTIMIZE_oper"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with table history - Identify the type of `OPTIMIZE` operation

[← Retrieve table history](<01_Retrieve_table_history.md>) · [Time travel →](<03_Time_travel.md>) · section 2/5 of [Work with table history](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Audit every write to a Delta Lake or Apache Iceberg table with DESCRIBE HISTORY, query earlier versions with time travel, and restore a table to a past state.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/history](https://learn.microsoft.com/en-us/azure/databricks/tables/history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Auto compaction, liquid clustering, and Z-ordering all appear in table history as `OPTIMIZE` operations. To determine which one ran, inspect the `operationParameters` column.

To classify every `OPTIMIZE` operation in a table's history, run the following:

```sql
SELECT
  version,
  timestamp,
  CASE
    WHEN operationParameters.clusterBy IS NOT NULL AND operationParameters.clusterBy <> '[]' THEN 'Liquid clustering'
    WHEN operationParameters.zOrderBy IS NOT NULL AND operationParameters.zOrderBy <> '[]' THEN 'Z-ordering'
    WHEN operationParameters.auto = 'true' THEN 'Auto compaction'
    ELSE 'Manual OPTIMIZE'
  END AS optimize_type,
  operationParameters.auto AS is_auto_compaction,
  operationParameters.clusterBy AS cluster_by,
  operationParameters.zOrderBy AS z_order_by,
  operationMetrics.numRemovedFiles AS files_compacted,
  operationMetrics.numAddedFiles AS files_added,
  operationMetrics.numRemovedBytes AS bytes_removed,
  operationMetrics.numAddedBytes AS bytes_added
FROM (DESCRIBE HISTORY table_name)
WHERE operation = 'OPTIMIZE'
ORDER BY version DESC;
```

The following sections describe each `operationParameters` value in detail. For definitions of the `operationMetrics` keys that the preceding query selects, see [Operation metrics](<../history_schema/_index.md>).

### Auto compaction

Auto compaction sets the `auto` parameter to `true`. Azure Databricks triggers auto compaction automatically after a write. When `auto` is `false`, a user or scheduled job ran the `OPTIMIZE` command.

For example, an auto compaction operation shows the following:

```text
operationParameters: {
  "auto": "true"
}
```

For more information about auto compaction, see [Auto compaction](<../tune_file_size/_index.md>).

### Liquid clustering

Liquid clustering populates the `clusterBy` parameter with the clustering column names. An empty `clusterBy` array (`[]`) indicates file compaction only.

For example, an operation that clustered data by the `date` and `region` columns shows the following:

```text
operationParameters: {
  "clusterBy": "[\"date\",\"region\"]"
}
```

For more information about liquid clustering, see [Use liquid clustering for tables](<../clustering/_index.md>).

### Z-ordering

Z-ordering populates the `zOrderBy` parameter with the Z-order column names. An empty `zOrderBy` array (`[]`) indicates that the operation didn't apply Z-ordering.

For example, an operation that applied Z-ordering on the `date` column shows the following:

```text
operationParameters: {
  "zOrderBy": "[\"date\"]"
}
```

### Operation scope

The `predicate` parameter indicates whether the operation ran on the full table or only part of it:

- An empty `predicate` array (`[]`) means the operation ran on the entire table.
- A populated `predicate` array means a targeted `OPTIMIZE table_name WHERE <partition_predicate>` command ran on only the partitions that match the predicate.

For example, an operation targeted at the partitions matching `year = 2024` shows the following:

```text
operationParameters: {
  "predicate": "[\"'year = 2024\"]"
}
```
