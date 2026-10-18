---
id: "TOOLS/Databricks/MS_Learn/21_Tables/aqe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Adaptive query execution

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe)

<!-- explainer:start -->
> **From Microsoft Learn** - Adaptive query execution (AQE) re-optimizes Spark queries at runtime in Azure Databricks, coalescing partitions, switching join strategies, and handling skew.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe](https://learn.microsoft.com/en-us/azure/databricks/optimizations/aqe); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Adaptive query execution (AQE) is query re-optimization that occurs during query execution.

Before a query runs, the optimizer chooses a query plan based on estimates of the data size. Those estimates might be wrong if table statistics are missing or stale, if the data is skewed, or for later steps in a complex query. A plan built on wrong estimates might use a slow join strategy, create too many small tasks after a shuffle, or create a few oversized tasks that hold up the whole stage. AQE fixes these problems by re-optimizing the plan while the query runs, based on the actual size of the data.

At the end of each shuffle or broadcast exchange, Azure Databricks has accurate statistics for the data produced so far. AQE uses these statistics to choose a better physical strategy, pick an optimal number and size of post-shuffle partitions, or apply optimizations that otherwise require query hints, such as skew join handling.

AQE is enabled by default. You don't need to change your queries to benefit from it. Check whether AQE changed a query plan when you troubleshoot a slow query. Tune AQE settings only when the defaults don't fit your workload. See [Query plans](#query-plans) and [Configuration](#configuration).

## Sections (read in order)

1. [Capabilities](<01_Capabilities.md>)
2. [Query plans](<02_Query_plans.md>)
3. [Identify applied optimizations in a query plan](<03_Identify_applied_optimizations_in.md>)
4. [Configuration](<04_Configuration.md>)
5. [Frequently asked questions (FAQ)](<05_Frequently_asked_questions_FAQ.md>)
