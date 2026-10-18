---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/caching"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/caching"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dataset optimization and caching

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/caching)

<!-- explainer:start -->
> **From Microsoft Learn** - AI/BI dashboards cache query results to improve load times. This page explains how dashboard caching and dataset optimizations work, when dashboards use cached results, and when they rerun queries against a SQL warehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/caching](https://learn.microsoft.com/en-us/azure/databricks/dashboards/caching); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI/BI dashboards cache query results to improve load times. This page explains how dashboard caching and dataset optimizations work, when dashboards use cached results, and when they rerun queries against a SQL warehouse.

## Query performance

You can inspect queries and their performance in the workspace query history. The query history shows SQL queries performed using SQL warehouses. Click ![History icon.](<../_media/historyicon_ea60e6_a426eb.svg>) **Query History** in the sidebar to view the query history. See [Query history](<../09_Data_warehousing/query_history.md>).

For dashboard datasets, Azure Databricks applies performance optimizations depending on the result size of the dataset. For information about dataset performance thresholds, see [Dataset performance thresholds](<limits.md#dataset-limits>).

## Dataset optimizations

Your dashboards optimize for speed by performing filtering and aggregation operations, driven by filters or visualization settings, directly in your browser when possible. These performance optimizations have the following limits:

| Dataset Size | Processing Behavior |
| --- | --- |
| Small (≤ 100K rows and ≤ 100MB) | For optimal dashboard speed, filtering and aggregation run in your browser after the initial dataset loads. Because these operations are processed locally, they avoid further interaction with the data warehouse and don't appear in the query history. |
| Large (> 100K rows or > 100MB) | Filtering and aggregation are handled on the backend server instead of in your browser. The initial dataset query is wrapped in a SQL `WITH` clause, and the resulting query appears in the query history. |
| Combined queries (large datasets) | For visualization queries sent to the backend, separate visualization queries against the same dataset that share the same `GROUP BY` clauses and filter predicates are combined into a single query for processing. In this case, users may see a combined query in the query history that fetches results for multiple visualizations or filters. |

Note

Parameters substitute values directly into a query at runtime, so these operations always appear in the query history.

Note

Downloading a truncated table runs a query. When a table displays truncated results because the dataset exceeds 100,000 rows, downloading the data as CSV runs a query against the SQL warehouse. This query appears in the query history.

## Caching and data freshness

Note

To pre-compute and store dataset results so a published dashboard renders from stored data instead of rerunning queries on every interaction, use dataset materialization. See [Dataset materialization in AI/BI dashboards](<materialization/_index.md>).

Dashboards maintain a 24-hour result cache to optimize initial loading times, operating on a best-effort basis. This means that while the system always attempts to use historical query results linked to dashboard credentials to enhance performance, there are some cases where cached results cannot be created or maintained. Cached data has no specific memory limit or fixed query count.

To improve loading times, dashboards first check the dashboard cache. If no cache results are available, they check the generic [query result cache](<../09_Data_warehousing/query_caching.md>). These two caches invalidate differently. The query result cache never returns stale data, because a change to the underlying data invalidates all of its entries. The dashboard cache has different invalidation behavior. The dashboard cache can return results that are up to 24 hours old even when the underlying data has changed, and a change to the underlying data does not automatically invalidate or refresh the dashboard cache.

To reliably refresh the dashboard cache, configure a dashboard [schedule](#scheduled-queries). A change to the underlying data does not refresh the dashboard cache on its own, and refreshing the data as part of a pipeline step does not refresh the dashboard cache. Other than a scheduled refresh, the dashboard cache updates only when a dashboard runs a query that the cache cannot serve.

Note

Serving results from the dashboard cache does not start the SQL warehouse. When a dashboard returns cached results, Azure Databricks reads from the cache without running a query, so the underlying SQL warehouse does not need to be running. The warehouse starts only when a dashboard runs a query that the cache cannot serve.

For multi-page dashboards, the following apply:

- Editing a draft dashboard loads and caches all datasets.
- When viewers open a published dashboard, only datasets that support the active page are run and cached.
- If a schedule is set, all datasets refresh according to the schedule, and those results are cached.

The following table explains how caching varies by dashboard status and credentials:

| Dashboard type | Caching type |
| --- | --- |
| Dashboard published with shared data permissions | Shared cache. All viewers see the same results. |
| Draft dashboard or dashboard published with individual data permissions | Per user cache. Viewers see results based on their data permissions. |

Dashboards automatically use cached query results if the results were retrieved less than 24 hours ago, even if the underlying data changed after the last query. If stale results exist and parameters are applied to the dashboard, queries will rerun unless the same parameters were used in the past 24 hours. Similarly, applying filters to datasets exceeding 100,000 rows prompts queries to rerun unless the same filters were previously applied in the last 24 hours.

### Current timestamp functions and cache invalidation

Using `current_timestamp()` or similar functions in your SQL query does not invalidate the dashboard-level cache. However, these functions do invalidate the query result cache, which inspects the SQL query, and trigger a cache refresh.

## Scheduled queries

Adding a schedule to a dashboard published with shared data permissions can significantly speed up the initial loading process for all dashboard viewers.

For each scheduled dashboard update, the following occurs:

- All SQL logic that defines datasets runs on the designated time interval.
- Results populate the query result cache and help to improve initial dashboard load time.
