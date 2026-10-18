---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tune_file_size"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Control data file size

**Learn page, split into 6 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure target file size for Delta Lake and Apache Iceberg tables on Azure Databricks using auto compaction, optimized writes, or manual tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size](https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Manual tuning recommendations don't apply to Unity Catalog managed tables, which use automatic file size tuning. For new tables, use Unity Catalog managed tables with default settings.

In Databricks Runtime 13.3 LTS and above, Databricks recommends using clustering for table layout. See [Use liquid clustering for tables](<../clustering/_index.md>).

Databricks recommends using predictive optimization to automatically run `OPTIMIZE` and `VACUUM` for tables. See [Predictive optimization for Unity Catalog managed tables](<../predictive_optimization/_index.md>).

Auto compaction and optimized writes are always enabled for `MERGE`, `UPDATE`, and `DELETE` operations. You can't turn off this functionality.

Azure Databricks automatically tunes file sizes for Unity Catalog managed tables. For external tables and legacy workloads, you can configure auto compaction, optimized writes, and target file sizes to control how data is written and compacted.

For Unity Catalog managed tables, Databricks tunes most configurations automatically if you're using a SQL warehouse or Databricks Runtime 11.3 LTS or above.

If you're upgrading a workload from Databricks Runtime 10.4 LTS or below, see [Upgrade to background auto compaction](#upgrade).

## Sections (read in order)

1. [When to run `OPTIMIZE`](<01_When_to_run_OPTIMIZE.md>)
2. [Auto compaction](<02_Auto_compaction.md>)
3. [Optimized writes](<03_Optimized_writes.md>)
4. [Set a target file size](<04_Set_a_target_file_size.md>)
5. [Autotune file size based on table size](<05_Autotune_file_size_based_on_table.md>)
6. [Limit rows written in a data file](<06_Limit_rows_written_in_a_data_file.md>)
