---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/performance_insights"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query performance insights

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks returns query performance insights in query history and query profile, with recommendations to fix small files, data skew, and missing statistics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When your queries run, Azure Databricks returns query performance insights that flag opportunities to improve performance and report optimizations it already applied. Each insight includes a recommendation you can act on, such as compacting small files, collecting statistics, or resizing a warehouse.

## Sections (read in order)

1. [Find insights and recommendations for your query + Query optimization insights](<01_Find_insights_and_recommendations.md>)
2. [Data layout insights](<02_Data_layout_insights.md>)
3. [Compute and resource insights](<03_Compute_and_resource_insights.md>)
4. [Applied accelerations](<04_Applied_accelerations.md>)
