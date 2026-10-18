---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_profiling/01_Why_use_data_profiling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data profiling - Why use data profiling?

[← overview](<_index.md>) · [How data profiling works →](<02_How_data_profiling_works.md>) · section 1/4 of [Data profiling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about data profiling, which lets you monitor all of the tables in your account and track the performance of machine learning models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-quality-monitoring/data-profiling/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Quantitative metrics help you track and confirm the quality and consistency of your data over time. When you detect changes in your table's data distribution or corresponding model's performance, the tables created by data profiling can capture and alert you to the change and can help you identify the cause.

Data profiling helps you answer questions like the following:

- What does data integrity look like, and how does it change over time? For example, what is the fraction of null or zero values in the current data, and has it increased?
- What does the statistical distribution of the data look like, and how does it change over time? For example, what is the 90th percentile of a numerical column? Or, what is the distribution of values in a categorical column, and how does it differ from yesterday?
- Is there drift between the current data and a known baseline, or between successive time windows of the data?
- What does the statistical distribution or drift of a subset or slice of the data look like?
- How are ML model inputs and predictions shifting over time?
- How is model performance trending over time? Is model version A performing better than version B?

In addition, data profiling lets you control the time granularity of observations and set up custom metrics.

## Requirements

- Your workspace must be enabled for Unity Catalog and you must have access to Databricks SQL.
- To enable data profiling, you must have the following privileges:
  - `USE CATALOG` on the catalog and `USE SCHEMA` on the schema containing the table.
  - `SELECT` on the table.
  - `MANAGE` on the catalog, schema, or table.

Note

Data profiling uses serverless compute for jobs but does not require that your account be enabled for serverless compute. For information about tracking expenses, see [View data quality monitoring expenses](<../expense.md>).
