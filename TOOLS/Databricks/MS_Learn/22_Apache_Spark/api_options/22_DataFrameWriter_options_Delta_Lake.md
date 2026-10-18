---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/22_DataFrameWriter_options_Delta_Lake"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameWriter options - Delta Lake and Apache Iceberg

[← DataFrameWriter options - Avro](<21_DataFrameWriter_options_Avro.md>) · [DataFrameWriter options - CSV →](<23_DataFrameWriter_options_CSV.md>) · section 22/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 22/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when writing Delta Lake and Apache Iceberg tables.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `clusterByAuto` | `false` | `true`, `false` | Whether to enable automatic liquid clustering, where Azure Databricks selects clustering columns based on query patterns. Only valid with `mode("overwrite")`. Cannot be used with `append` mode. Available in Databricks Runtime 16.4 and above. Applies to [Use liquid clustering for tables](<../../21_Tables/clustering/_index.md>). |
| `mergeSchema` | None | `true`, `false` | Whether to enable schema evolution for the write operation. New columns in the source DataFrame are added to the target table schema. Applies to batch and streaming appends. Applies to [Update table schemas with schema evolution](<../../21_Tables/update_schema/_index.md>). |
| `overwriteSchema` | None | `true`, `false` | Whether to replace the table schema and partitioning when overwriting. Requires `mode("overwrite")` without `replaceWhere`. Cannot be used with `partitionOverwriteMode`. Applies to [Update table schemas with schema evolution](<../../21_Tables/update_schema/_index.md>). |
| `partitionOverwriteMode` | None | `static`, `dynamic` | The partition overwrite mode. Set this to `dynamic` to overwrite only partitions containing new data, leaving all other partitions unchanged. Legacy mode, not supported on serverless compute or Databricks SQL. Applies to [Selectively overwrite data with Delta Lake](<../../07_Data_Engineering/selective_overwrite/_index.md>). |
| `replaceOn` | None | A boolean expression string | A boolean expression that matches rows in the target table to replace with rows from the source query. Can reference columns from both the target table and the source query. Rows in the target that match a source row are deleted and replaced. If the source is empty, no deletions occur. Use `targetAlias` to disambiguate column references. Available in Databricks Runtime 17.1 and above. Applies to [Selectively overwrite data with Delta Lake](<../../07_Data_Engineering/selective_overwrite/_index.md>). |
| `replaceUsing` | None | A comma-separated list of column names | A comma-separated list of column names used to match rows between the target table and the source query. Both the target and the source must contain all listed columns. Rows in the target that match a source row under equality comparison are deleted and replaced. `NULL` values are treated as not equal and won't match. Available in Databricks Runtime 16.3 and above. Applies to [Selectively overwrite data with Delta Lake](<../../07_Data_Engineering/selective_overwrite/_index.md>). |
| `replaceWhere` | None | A predicate expression string | A predicate expression. Atomically overwrites only the records that match the predicate. Applies to [Selectively overwrite data with Delta Lake](<../../07_Data_Engineering/selective_overwrite/_index.md>). |
| `targetAlias` | None | Any string | A string alias for the target table. Use with `replaceOn` or `replaceWhere` to disambiguate column references when the condition references columns from both the target table and the source query. Applies to [Selectively overwrite data with Delta Lake](<../../07_Data_Engineering/selective_overwrite/_index.md>). |
| `txnAppId` | None | Any string | A unique string identifying the application for idempotent writes in `foreachBatch` operations. Use together with `txnVersion` to ensure exactly-once writes to multiple Delta Lake tables. Applies to [Use `foreachBatch` for idempotent table writes](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#idempot-write). |
| `txnVersion` | None | A monotonically increasing integer | A monotonically increasing number used as the transaction version for idempotent writes in `foreachBatch` operations. Use together with `txnAppId` to ensure exactly-once writes to multiple Delta Lake tables. Applies to [Use `foreachBatch` for idempotent table writes](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#idempot-write). |
| `optimizeWrite` | None | `true`, `false` | Whether to enable Auto Optimize Write for this write operation. Overrides the `spark.databricks.delta.optimizeWrite.enabled` configuration. Applies to [What is Delta Lake in Azure Databricks?](<../../21_Tables/delta/_index.md>). |
| `userMetadata` | None | Any string | A user-defined string appended to the commit metadata for the write operation. Visible in the output of `DESCRIBE HISTORY`. Applies to [Enrich tables with custom metadata](<../../21_Tables/custom_metadata.md>). |
