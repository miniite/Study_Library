---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/incremental_refresh"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incremental refresh for materialized views

**Learn page, split into 8 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh)

<!-- explainer:start -->
> **From Microsoft Learn** - Incremental refresh for materialized views detects changes in source data and recomputes only what changed, saving compute on serverless pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh](https://learn.microsoft.com/en-us/azure/databricks/ldp/incremental-refresh); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Incremental refresh on a materialized view detects changes in the source data and recomputes only the affected results, rather than recomputing the entire query. The following sections cover the semantics, requirements, supported SQL operations, and how to choose between materialized views and streaming tables.

For an overview of how pipelines refresh, see [How do pipelines refresh?](<../refresh.md>). Because incremental refresh requires serverless compute, see also [Serverless vs. classic compute for pipelines](<../serverless_vs_classic_compute.md>).

When running updates on materialized views using serverless pipelines, many queries can be incrementally refreshed. Incremental refreshes save compute costs by detecting changes in the data sources used to define the materialized view and incrementally computing the result.

## Sections (read in order)

1. [Refreshes run on serverless compute + What are the refresh semantics for materialized views?](<01_Refreshes_run_on_serverless_comput.md>)
2. [Data source considerations for materialized views](<02_Data_source_considerations_for_mat.md>)
3. [Optimize materialized views](<03_Optimize_materialized_views.md>)
4. [Refresh types for materialized views](<04_Refresh_types_for_materialized_vie.md>)
5. [Support for materialized view incremental refresh](<05_Support_for_materialized_view_incr.md>)
6. [Incrementalization insights](<06_Incrementalization_insights.md>)
7. [Determine the refresh type of an update](<07_Determine_the_refresh_type_of_an_u.md>)
8. [Refresh policy](<08_Refresh_policy.md>)
