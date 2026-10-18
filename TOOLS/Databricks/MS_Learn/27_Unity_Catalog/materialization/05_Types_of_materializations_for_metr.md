---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/materialization/05_Types_of_materializations_for_metr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialization for metric views - Types of materializations for metric views

[← Query rewrite mode](<04_Query_rewrite_mode.md>) · [Automatic query rewrite →](<06_Automatic_query_rewrite.md>) · section 5/7 of [Materialization for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Accelerate metric view queries with materialization: pre-computed aggregations, automatic incremental updates, and aggregate-aware query rewrite.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections explain the types of materialized views available for metric views and provide guidance on selecting the appropriate configuration for your data sources and query patterns.

### Aggregated type

This type pre-computes aggregations for specified measure and field combinations for targeted coverage.

Use an aggregated type when there are specific dimension and measure combinations that are queried frequently. With aggregated materializations, both [exact match](#exact-match) and [rollup match](#rollup-match) strategies apply, providing the best query performance for those patterns.

**For optimal aggregations**:

- Include the most commonly used dimensions in `GROUP BY` clauses.
- Include any potential filter columns (columns used in `WHERE` at query time).
- Materialize at the most detailed level your queries need. For example, a materialization at `(region, sku, event_day)` can serve all of the following:
  - `GROUP BY region`
  - `GROUP BY region, event_month`
  - `GROUP BY sku` with `WHERE region = 'US'`
- Avoid dimensions so granular that they produce mostly single-row groups (for example, a raw timestamp with millisecond precision). This has no benefit and inflates storage.
- Watch for non-additive measures. Non-additive measures can't be re-aggregated from partial results (for example, `COUNT(DISTINCT)`, `MEDIAN`, and percentiles) and require an exact match against a materialization.

A single aggregation can only serve queries that match its specific dimensions (exact match) or a subset of its dimensions (rollup match). Databricks recommends creating multiple aggregated materializations for different query shapes.

### Unaggregated type

This type materializes the entire unaggregated data model (the `source`, `joins`, `filter`, and `fields` fields) for wider coverage with less performance lift compared to the aggregated type.

Use an unaggregated type when any of the following are true:

- Your metric view involves expensive source transformations or joins.
- Query patterns are unpredictable or varied.
- All users querying the metric view must see consistency within the data.

With unaggregated materializations, expensive source views and joins compute once at refresh rather than on every query. When both aggregated and unaggregated materializations exist, Databricks computes the aggregated materializations from the unaggregated one. This provides a consistent snapshot and avoids redundant recomputation of the source. An unaggregated match is always eligible regardless of query shape, subject to the restrictions described in [Query rewrite mode](#query-rewrite-mode).

An unaggregated materialization doesn't help when the source is a direct table reference without a selective filter. In that case, it has no benefit over querying the source directly.

For additional guidance on how and when to use these materialization types, see [Choose a materialization type for metric views](<../choose_materialization_type.md>).
