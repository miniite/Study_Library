---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/level_of_detail"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use level of detail (LOD) expressions in metric views

**Learn page, split into 3 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail)

<!-- explainer:start -->
> **From Microsoft Learn** - Use level of detail expressions in metric views to control aggregation granularity independently of the fields in your query.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Level of detail (LOD) expressions let you specify the granularity at which to calculate aggregations, independently of the fields (also called dimensions) in your query. This lets you compute metrics like percent of total, where the denominator aggregates at a coarser grain than the query.

## Sections (read in order)

1. [What are level of detail expressions? + Fixed level of detail](<01_What_are_level_of_detail_expressio.md>)
2. [Coarser level of detail](<02_Coarser_level_of_detail.md>)
3. [Finer level of detail](<03_Finer_level_of_detail.md>)
