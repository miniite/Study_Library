---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tune_file_size/06_Limit_rows_written_in_a_data_file"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Control data file size - Limit rows written in a data file

[← Autotune file size based on table size](<05_Autotune_file_size_based_on_table.md>) · [overview ↑](<_index.md>) · section 6/6 of [Control data file size](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Configure target file size for Delta Lake and Apache Iceberg tables on Azure Databricks using auto compaction, optimized writes, or manual tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size](https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Occasionally, tables with narrow data might encounter an error where the number of rows in a given data file exceeds the support limits of the Parquet format. To avoid this error, you can use the SQL session configuration `spark.sql.files.maxRecordsPerFile` to specify the maximum number of records to write to a single file for a table. Specifying a value of zero or a negative value represents no limit.

You can also use the DataFrameWriter option `maxRecordsPerFile` when using the DataFrame APIs to write to a table. When `maxRecordsPerFile` is specified, the value of the SQL session configuration `spark.sql.files.maxRecordsPerFile` is ignored.

Note

Databricks does not recommend using `maxRecordsPerFile` unless it is necessary to avoid the error. This setting might be necessary for some Unity Catalog managed tables with very narrow data.

## Upgrade to background auto compaction

Background auto compaction is available for Unity Catalog managed tables. Background auto compaction doesn't require predictive optimization. When migrating a legacy workload or table, do the following:

1. Remove the Spark config `spark.databricks.delta.autoCompact.enabled` (Delta) or `spark.databricks.iceberg.autoCompact.enabled` (Iceberg) from cluster or notebook configuration settings.
2. For each table, run `ALTER TABLE <table_name> UNSET TBLPROPERTIES (delta.autoOptimize.autoCompact)` (Delta) or `ALTER TABLE <table_name> UNSET TBLPROPERTIES (iceberg.autoOptimize.autoCompact)` (Iceberg) to remove any legacy auto compaction settings.

After removing these legacy configurations, background auto compaction triggers automatically for all Unity Catalog managed tables.
