---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/materialization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialization for metric views

**Learn page, split into 7 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization)

<!-- explainer:start -->
> **From Microsoft Learn** - Accelerate metric view queries with materialization: pre-computed aggregations, automatic incremental updates, and aggregate-aware query rewrite.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Materialization for metric views accelerates queries by using materialized views to pre-compute aggregations. Lakeflow pipelines orchestrate user-defined materialized views for a given metric view. At query time, the query optimizer routes queries to the best materialized view using automatic aggregate-aware query matching (query rewriting). You query the metric view as usual, with no additional manual effort. Databricks refreshes the materializations to keep them up to date. It also chooses which materialization to query for faster queries at lower cost.

## Sections (read in order)

1. [How materialization works](<01_How_materialization_works.md>)
2. [Requirements](<02_Requirements.md>)
3. [Configuration reference](<03_Configuration_reference.md>)
4. [Query rewrite mode](<04_Query_rewrite_mode.md>)
5. [Types of materializations for metric views](<05_Types_of_materializations_for_metr.md>)
6. [Automatic query rewrite](<06_Automatic_query_rewrite.md>)
7. [Materialization lifecycle](<07_Materialization_lifecycle.md>)
