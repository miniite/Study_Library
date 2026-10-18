---
id: "TOOLS/Databricks/MS_Learn/21_Tables/tune_file_size/01_When_to_run_OPTIMIZE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Control data file size - When to run `OPTIMIZE`

[← overview](<_index.md>) · [Auto compaction →](<02_Auto_compaction.md>) · section 1/6 of [Control data file size](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Configure target file size for Delta Lake and Apache Iceberg tables on Azure Databricks using auto compaction, optimized writes, or manual tuning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size](https://learn.microsoft.com/en-us/azure/databricks/tables/tune-file-size); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Auto compaction and optimized writes each reduce small file problems, but are not a full replacement for `OPTIMIZE`. For tables larger than 1 TB, Databricks recommends running `OPTIMIZE` on a schedule to further consolidate files. Databricks recommends liquid clustering for enhanced data skipping. When liquid clustering is enabled, `OPTIMIZE` automatically reorganizes data by the clustering keys. See [Use liquid clustering for tables](<../clustering/_index.md>).

For Unity Catalog managed tables, [predictive optimization](<../predictive_optimization/_index.md>) automatically runs `OPTIMIZE` on tables with predictive optimization enabled.

## Auto optimize

*Auto optimize* describes the settings `autoOptimize.autoCompact` and `autoOptimize.optimizeWrite`. See [Auto compaction](#auto-compact) and [Optimized writes](#optimized-writes).
