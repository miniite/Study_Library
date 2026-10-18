---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_profiling/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data profiling - Limitations

[← How data profiling works](<02_How_data_profiling_works.md>) · [Start using data profiling →](<04_Start_using_data_profiling.md>) · section 3/4 of [Data profiling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about data profiling, which lets you monitor all of the tables in your account and track the performance of machine learning models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Profiling supports the following table formats:
  - Delta Lake tables. The table can be a managed table, external table, view, materialized view, or streaming table.
  - Iceberg tables managed by Unity Catalog.
- Profiles created over materialized views do not support incremental processing.
- Not all regions are supported. For regional support, see the column **Data profiling** in the table [AI and machine learning features availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#ai-ml-azure).
- Profiles created using the time series or inference analysis modes only compute metrics over the last 30 days. If you need to adjust this, contact your Databricks account team.
- The maximum table size for a snapshot profile is 4TB. For larger tables, use time series profiles instead.
