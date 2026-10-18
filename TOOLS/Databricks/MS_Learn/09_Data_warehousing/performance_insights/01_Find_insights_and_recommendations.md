---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/performance_insights/01_Find_insights_and_recommendations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query performance insights - Find insights and recommendations for your query + Query optimization insights

[← overview](<_index.md>) · [Data layout insights →](<02_Data_layout_insights.md>) · section 1/4 of [Query performance insights](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Databricks returns query performance insights in query history and query profile, with recommendations to fix small files, data skew, and missing statistics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights](https://learn.microsoft.com/en-us/azure/databricks/sql/user/queries/performance-insights); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Find insights and recommendations for your query

Insights appear in your [query history](<../query_history.md>) and in the [query profile](<../query_profile/_index.md>). The query details panel shows a summary of insights, ranked by their estimated effect on total task duration. The **Performance insights** tab in the query profile shows the full detail for each insight.

## Optimize with Genie Code

When a query has actionable insights, select **Optimize** to open Genie Code. For insights that require a query change, Genie Code rewrites the query and presents the changes for your approval. For insights that involve table or compute changes, Genie Code summarizes the recommended actions as plain-language text.

To learn more about working with Genie Code, see [Genie Code](<../../11_Genie/genie_code.md>).

### COVERAGE\_FILTER\_KEYS\_CLUSTERING

The table is [clustered](<../../21_Tables/clustering/_index.md>) by one or more keys that aren't used in filters during the table scan.

**Recommendation:** Add filters on the clustering keys to reduce bytes read.

### COVERAGE\_FILTER\_KEYS\_PARTITIONING

The table is [partitioned](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-partition) by one or more keys that aren't used in filters during the table scan.

**Recommendation:** Add filters on the partitioning keys to reduce bytes read.

### COVERAGE\_PHOTON

[Photon](<../../18_Compute/photon.md>) can't accelerate this operation, so the query uses the standard runtime engine.

**Recommendation:** Review [Photon limitations](<../../18_Compute/photon.md>) and adjust the query to use a supported execution path.

### EXPLODING\_JOIN

The [join](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-join) produces significantly more rows than it reads.

**Recommendation:** Determine which result subset you need, then update the join condition or reduce the number of input rows from both relations.

### FLOW\_FULL\_RECOMPUTE

The [flow](<../../07_Data_Engineering/flows.md>) runs as a [full recompute](<../../07_Data_Engineering/monitor_event_log_schema/_index.md>).

**Recommendation:** Rewrite the query for [incremental support](<../../07_Data_Engineering/monitor_event_log_schema/_index.md>) to reduce bytes read.

### REDUNDANT\_AGGREGATION

An [aggregate](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/aggregate) operation did not change the query result.

**Recommendation:** Remove the aggregate or apply [primary and foreign key constraints](<../query_optimization_constraints.md>).

### REDUNDANT\_JOIN

An [outer join](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-join) did not change the outer side's row count, and no columns from the joined table are used.

**Recommendation:** Remove the join or apply [primary key or unique constraints](<../query_optimization_constraints.md>).

### SELECTIVE\_JOIN

The [join](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-join) produces significantly fewer rows than it reads.

**Recommendation:** Determine which result subset you need, then add filters before the join to reduce input rows.

### WIDE\_PROJECTION

The query [projects](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-column-list) all columns from the table.

**Recommendation:** Project only the columns you need to reduce bytes read.
