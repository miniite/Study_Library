---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/performance_insights/04_Applied_accelerations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query performance insights - Applied accelerations

[← Compute and resource insights](<03_Compute_and_resource_insights.md>) · [overview ↑](<_index.md>) · section 4/4 of [Query performance insights](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Databricks returns query performance insights in query history and query profile, with recommendations to fix small files, data skew, and missing statistics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These insights describe optimizations that Azure Databricks already applied during query execution. They appear in the **Performance insights** tab with an **Accelerated** label and do not require action.

### AUTO\_LIQUID\_CLUSTERING

This query read less data because its tables use [Automatic Liquid Clustering](<../../21_Tables/clustering/_index.md>). Azure Databricks continuously clusters each table by the keys it learns from your workload, so scans skip files that can't match your filters. No tuning or manual partitioning is required.

### HISTORY\_BASED\_JOIN\_STRATEGY

Azure Databricks optimized this query's [join](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-hints#join-hints) using measurements from previous runs of similar queries. It chose a broadcast join instead of shuffling data across the cluster, based on your workload history. No query change is required.

### METRIC\_VIEW\_MATERIALIZATION\_MATCH

This query returned faster because Azure Databricks served results from a precomputed [materialization](<../../27_Unity_Catalog/materialization/_index.md>) instead of recomputing them from the metric view's live source tables. When a materialization is defined for a metric view, the optimizer automatically matches incoming queries against it and serves pre-aggregated results when possible.

### SHORT\_QUERY\_PRIORITIZATION

Even though the cluster was at capacity, Azure Databricks predicted this query would be short-running and ran it immediately through a fast path instead of holding it in the queue behind heavier queries. This keeps interactive workloads responsive under load.

## Additional resources

For a broader overview of performance best practices, see the [Comprehensive Guide to Optimize Databricks, Spark and Delta Lake Workloads](https://www.databricks.com/discover/pages/optimize-data-workloads-guide).
