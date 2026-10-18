---
id: "TOOLS/Databricks/MS_Learn/21_Tables/history_schema/02_Understanding_partitionBy_in_opera"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/history-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table history schema and operation metrics - Understanding `partitionBy` in operation parameters

[← History schema](<01_History_schema.md>) · [Operation metrics →](<03_Operation_metrics.md>) · section 2/3 of [Table history schema and operation metrics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Look up the columns DESCRIBE HISTORY returns for Delta Lake and Apache Iceberg tables, plus the operationParameters and operationMetrics values per operation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/history-schema](https://learn.microsoft.com/en-us/azure/databricks/tables/history-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `partitionBy` field in table history is only meaningful for CREATE and OVERWRITE operations that define or change a table's partition schema.

For append operations to existing tables (APPEND, INSERT, UPDATE, DELETE, MERGE), this field might show an empty array `[]` or partition columns depending on the write method used (`.save()` vs `.saveAsTable()`).

This inconsistency is expected behavior and doesn't affect how data is written to partitions. You shouldn't use it to validate append operations.

### Example

Consider a table partitioned by the `date` column. When you create the table, `partitionBy` is populated:

```python
df.write.format("delta") \
  .partitionBy("date") \
  .saveAsTable("sales_data")
```

The CREATE operation in history shows:

```text
operationParameters: {
  "mode": "ErrorIfExists",
  "partitionBy": "[\"date\"]"
}
```

When you append data to this table, `partitionBy` shows an empty array:

```python
new_df.write.format("delta") \
  .mode("append") \
  .saveAsTable("sales_data")
```

The APPEND operation shows:

```text
operationParameters: {
  "mode": "Append",
  "partitionBy": "[]"
}
```

The empty `partitionBy` value is expected. The data is still written to the correct partitions based on the table's existing partition schema. Note that `.save()` to a path might show partition columns in this field, but this difference is an implementation detail and doesn't affect write behavior.
