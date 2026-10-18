---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_profiling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data profiling

**Learn page, split into 4 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about data profiling, which lets you monitor all of the tables in your account and track the performance of machine learning models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes data profiling. It gives an overview of the components and usage of data profiling.

Data profiling provides summary statistics for a table, computing profiling metrics over time so you can easily view historical trends. It is useful for in-depth monitoring of all key metrics for select tables. You can also use it to track the performance of machine learning models and model-serving endpoints by profiling inference tables that contain model inputs and predictions. The diagram shows the flow of data through data and ML pipelines in Databricks, and how you can use profiling to continuously track data quality and model performance.

![Data profiling overview](<../../_media/lakehouse_monitoring_overview_4b653a_bf3b14.png>)

## Sections (read in order)

1. [Why use data profiling?](<01_Why_use_data_profiling.md>)
2. [How data profiling works](<02_How_data_profiling_works.md>)
3. [Limitations](<03_Limitations.md>)
4. [Start using data profiling](<04_Start_using_data_profiling.md>)
