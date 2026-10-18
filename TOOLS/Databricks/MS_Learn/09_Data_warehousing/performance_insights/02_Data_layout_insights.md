---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/performance_insights/02_Data_layout_insights"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query performance insights - Data layout insights

[← Find insights and recommendations for your query + Query optimization insights](<01_Find_insights_and_recommendations.md>) · [Compute and resource insights →](<03_Compute_and_resource_insights.md>) · section 2/4 of [Query performance insights](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Databricks returns query performance insights in query history and query profile, with recommendations to fix small files, data skew, and missing statistics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### CONCURRENT\_WRITE

Concurrent writes to the table cause [conflicts](<../../21_Tables/row_level_concurrency/_index.md>) that are automatically resolved or fail.

**Recommendation:** Review [Delta history](<../../21_Tables/history/_index.md>) to identify concurrent writes and adjust scheduling to avoid conflicts.

### COVERAGE\_STATS\_DELTA

[Delta data skipping](<../../21_Tables/data_skipping.md>) statistics are missing or incomplete for the table scan file filters, so the query uses in-file filtering.

The statistics status for each filter can be one of the following:

- **Full:** Statistics are available for all filters.
- **Partial:** Statistics are available for a subset of filters.
- **Unavailable:** Statistics are not available for any filter.
- **Unused:** Statistics can't be used because the filter converts the data type.

**Recommendation:** [Collect Delta statistics](<../../21_Tables/data_skipping.md#stats-cols>) to reduce bytes read.

### COVERAGE\_STATS\_OPTIMIZER

[Cost-based optimizer](<../../21_Tables/cbo.md>) statistics are missing or incomplete, so the query plan uses standard heuristics.

**Recommendation:** [Collect statistics](<../../21_Tables/cbo.md#stats>) to enable the optimizer to produce a better plan.

### DATA\_FILE\_SIZE

The table scan reads many small files, which increases scan time.

**Recommendations:**

- Enable [Predictive Optimization](<../../21_Tables/predictive_optimization/_index.md>) on the table to optimize file sizes automatically.
- Run [OPTIMIZE](<../../21_Tables/optimize.md>) to compact small files.
- Switch to [liquid clustering](<../../21_Tables/clustering/_index.md>) for [partitioned](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-partition) tables, because Predictive Optimization can't compact small files across partitions.

### DATA\_SKEW

Data is distributed unevenly across computing resources.

**Recommendation:** Review the data distribution, then use key salting or pre-aggregation to balance the workload.

### MANUAL\_DATA\_LAYOUT

The table is manually optimized and can benefit from [Automatic Liquid Clustering](<../../21_Tables/clustering/_index.md>).

**Recommendations:**

- [Convert the table](<../../21_Tables/convert_to_managed/_index.md>) from external to [managed](<../../21_Tables/managed/_index.md>) for better performance and automatic maintenance.
- Enable [Predictive Optimization](<../../21_Tables/predictive_optimization/_index.md>) on the table for automatic maintenance operations.
- Enable automatic clustering on the table to reduce bytes read.
