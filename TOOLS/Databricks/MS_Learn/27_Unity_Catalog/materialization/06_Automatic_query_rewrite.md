---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/materialization/06_Automatic_query_rewrite"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Materialization for metric views - Automatic query rewrite

[← Types of materializations for metric views](<05_Types_of_materializations_for_metr.md>) · [Materialization lifecycle →](<07_Materialization_lifecycle.md>) · section 6/7 of [Materialization for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Accelerate metric view queries with materialization: pre-computed aggregations, automatic incremental updates, and aggregate-aware query rewrite.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/materialization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you query a metric view, query rewrite automatically routes your query to the best available materialization. It uses three query rewrite strategies: exact match, rollup match, and unaggregated match.

![Aggregate-aware query rewriting](<../../_media/aggregate_aware_update_f3a91f_f558aa.png>)

The query automatically runs on the best materialization instead of the base tables using this algorithm:

1. First, the query optimizer attempts an exact match.
2. If there is no exact match, the query optimizer attempts a rollup match.
3. If there is no rollup match and an unaggregated materialization exists, the query optimizer tries an unaggregated match.
4. If there is no unaggregated match, the query reads directly from the source tables.

The following sections explain how each strategy works.

![Query rewrite match strategies](<../../_media/match_strategies_873904_9f4ebf.png>)

Note

Materializations must finish materializing before query rewrite can take effect.

### Exact match

The query asks for exactly what was pre-computed in the materialization. Query rewrite reads the stored result with no extra work, enabling fast results.

To qualify for exact match:

- The query's `GROUP BY` expressions must exactly match the materialization dimensions.
- The query's measures must be a subset of the materialization measures.

For example, a materialization has dimensions `[region, order_date]` and measures `[total_revenue, order_count]`. A query that groups by `region` and `order_date` and asks for `total_revenue` is an exact match, because the dimensions are the same and the measure was pre-computed.

### Rollup match

The query asks for a summary at a coarser level than what was pre-computed. The optimizer reads the pre-computed result and re-aggregates it up to the level the query needs.

To qualify for rollup match:

- **Coarser grain**: The query groups by fewer dimensions or a broader time granularity than the materialization.
- **All measures are additive**: Every measure your query asks for must be one that can be correctly recomputed by combining partial results (for example, `SUM` of `SUM`s or `MAX` of `MAX`es). `MEDIAN` can't be rolled up because it relies on the group distribution.
- **Any participating filters must be deterministic expressions**: If your query has a `WHERE` clause, the filter must always produce the same result for the same input. For example, `WHERE region = 'US'` is deterministic, but expressions such as `rand()` or `uuid()` are not.

Rollup match isn't eligible for non-additive measures, because they can't be correctly re-aggregated from partial results. See [Additive measures](#additive-measures).

For example, using the same materialization with dimensions `[region, order_date]` and measures `[total_revenue, order_count]`, a query that groups by only `region` and asks for `total_revenue` is a rollup match. The query needs fewer dimensions than what was materialized, so the engine collapses the daily totals into region-level totals.

Note

Rollup match is not available when the metric view uses a `one_to_many` join. In that case, every materialization falls back to [exact match](#exact-match) only. For details on one-to-many joins, see [One-to-many joins](<../yaml_reference/04_Joins.md#one-to-many-joins>).

### Additive measures

A measure is *additive* if its aggregate result can be correctly recomputed by re-aggregating from existing aggregated materializations. This is the core requirement for rollup matching.

Any aggregate using `DISTINCT` (for example, `COUNT(DISTINCT)`, `SUM(DISTINCT)`) is non-additive and can't be rolled up.

The following functions are additive:

- `SUM`
- `COUNT`
- `MIN`
- `MAX`
- `BIT_AND`
- `BIT_OR`
- `BIT_XOR`
- `BOOL_AND`
- `BOOL_OR`

Additional restrictions apply to additive measures:

- The measure definition must contain exactly one aggregate function. A measure whose definition combines multiple aggregates (for example, `sum(cost) + min(revenue)`) isn't eligible for rollup matching.
- If the measure definition includes a `FILTER` clause, it must be deterministic.
- The measure can't be a window measure (for example, a rolling 7-day total or year-over-year comparison defined with a window block).

The following table summarizes how common measure patterns map to match types:

| Measure pattern | Match type | Reason |
| --- | --- | --- |
| Single additive aggregate (`SUM`, `COUNT`, `MIN`, `MAX`) | Rollup eligible | Can be re-aggregated from partial results |
| `COUNT(DISTINCT)` or other non-additive aggregate | Exact match only | Can't be re-aggregated |
| Multiple aggregates in one expression (`SUM(x) + MIN(y)`) | Exact match only | Can't isolate individual aggregates for rollup |
| Additive aggregate with deterministic `FILTER` | Rollup eligible | Filter is deterministic, aggregate is additive |
| Window measure | Exact match only | Window frame depends on the exact grain |

### Unaggregated match

The query doesn't match any pre-computed aggregation, but the expensive prep work (joins and filters) is already done. Query rewrite starts from the prepared dataset of the unaggregated materialization instead of going back to the source tables.

If an unaggregated materialization exists, this strategy is always eligible as a fallback before going to source. Any query shape can use it, subject to the restrictions described in [Query rewrite mode](#query-rewrite-mode).

For example, your query groups by `category` and asks for `unique_customers`, but no aggregated materialization includes those fields and measures. However, an unaggregated materialization exists with the joined, filtered dataset ready. The query optimizer reads from that prepared dataset and runs `GROUP BY category, COUNT(DISTINCT customer_id)` at query time, instead of re-joining the raw tables from scratch.

### Verify a query is using materialized views

There are two ways to check if a query is using a materialized view:

- Run `EXPLAIN EXTENDED` on your query to see the query plan. If the materialization was used, the leaf node includes `__materialization_mat_<pipeline ID>___metric_view_mat_` and the name of the materialization from the YAML file.
- Look at the query profile for a [metric view materialization match insight](<../../09_Data_warehousing/performance_insights/_index.md>), as shown below.

![Query profile showing a metric view materialization match insight](<../../_media/query_profile_visibility_964863_9648dc.png>)
