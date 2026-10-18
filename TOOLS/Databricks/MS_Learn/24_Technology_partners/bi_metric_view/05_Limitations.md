---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/bi_metric_view/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use BI compatibility mode to query metric views - Limitations

[← Dimensions vs. measures](<04_Dimensions_vs_measures.md>) · [overview ↑](<_index.md>) · section 5/5 of [Use BI compatibility mode to query metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to enable BI compatibility mode to query Databricks Unity Catalog metric views from external BI tools.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/bi-metric-view); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

BI compatibility mode has limited control over how BI tools generate and process queries. The following limitations apply.

### Only use SUM for measure aggregations

Always leave the aggregation type set to `SUM` for measure columns. All aggregation functions (`SUM`, `COUNT`, `MIN`, `MAX`) are rewritten to the underlying measure definition, so they all return the same result. Selecting a different aggregation type can lead to unexpected behavior:

- `AVG` shows `1.0` because some BI tools compute `AVG` as `SUM / COUNT` internally, and both return the same measure value.
- Count (Distinct), Standard Deviation, Variance, and Median generate query patterns that are incompatible with the rewrite mechanism and produce errors or incorrect results.

If you need a different aggregation, modify the measure definition in the metric view. All aggregation types are fully supported within metric view definitions.

### Grand totals for non-additive measures

Some BI tools calculate grand totals by reaggregating per-group values on the client side rather than issuing a separate query. This produces correct results for additive measures (for example, `SUM(revenue)`) because reaggregating locally gives the correct answer.

However, for non-additive measures (for example, `SUM(revenue) / COUNT(DISTINCT customer)`, or any ratio, percentage, or expression involving `DISTINCT`), grand totals might display incorrect values because summing pre-grouped ratios is not mathematically equivalent to computing the ratio over the full data set.

### Quantitative slicers on measure columns

A quantitative (range) slicer on a measure column may not work as expected. Some BI tools may query for the `MIN` and `MAX` of the measure to determine the slider range, but both are rewritten to the same underlying measure value, collapsing the range to a single point. Filters on measures still work. Only range slicers are affected.

### Measures can't be used as categorical or dimensional values

If you use a measure column as a categorical value (for example, as an axis, legend, or slicer), the query fails and returns the following error:

```text
[METRIC_VIEW_MEASURE_IN_GROUP_BY] '<measure>' measure columns cannot be used in GROUP BY clause or as categorical values. We recommend wrapping them with an aggregate function such as SUM() for the expected behavior. SQLSTATE: 42K0E
```

Several BI tool features depend on treating a measure column as a discrete dimension, so they produce the same error. For example, in Tableau:

- A histogram built on a measure column (for example, from **Show Me**) fails because it bins the measure.
- Bins created from a measure column appear to succeed, but fail with the preceding error when you add them to a visualization.

To use a measure in these features, define an equivalent dimension or measure in the metric view definition.

### Calculated fields with multiple measures

Calculated fields that reference a single measure work correctly. Some BI tools fetch the aggregated result first and then perform the calculation on the client side (for example, bucketing revenue into low, medium, and high categories).

However, expressions that combine multiple measure columns inside a single aggregate (for example, `SUM(m1 + m2)`) are not rewritten by BI compatibility mode and produce errors or unexpected results.

### Features that require joins

Metric views can't be joined with other tables or with another metric view. Any query that joins a metric view fails with the following error:

```text
[METRIC_VIEW_JOIN_NOT_SUPPORTED] The metric view is not allowed to use joins.
```

This affects more than explicit joins. Some BI tool features automatically generate SQL that joins to a subquery or temporary table, so they fail with the same error even when you don't add a join. In Tableau, the following features can compile to joins and might not work with BI compatibility mode. To use each one, model the equivalent logic in the metric view definition:

- Joins and relationships defined in the data source. Model the join in the metric view definition itself.
- Top N filters, conditional filters, sets, and conditional sets, which Tableau implements as a subquery that joins back to the main query. Model the value you rank or filter by as a separate dimension in the metric view.
- Level of detail (LOD) expressions (`FIXED`, `INCLUDE`, `EXCLUDE`), which Tableau often computes using a separate subquery that joins to the main query. Whether a given expression succeeds depends on the query that Tableau generates. You can model many LOD expressions as measures in the metric view.

### Materialized metric views

BI compatibility mode supports querying metric views that use materializations. When you query a materialized metric view, the query optimizer automatically routes the query to a suitable materialization for faster performance, or falls back to the source data when no suitable materialization is available. This routing is transparent and doesn't change how you build reports.

Keep the following caveats in mind:

- **Data freshness**: Query results can reflect data from the most recent materialization refresh rather than the latest source data. In the default `relaxed` query rewrite mode, the optimizer uses a materialization without checking whether it is up to date.
- **Refresh behavior**: Materializations refresh on the schedule defined in the metric view. You can also trigger a manual refresh by running `REFRESH MATERIALIZED VIEW`. A materialization must finish refreshing before the optimizer uses it for query rewrite.

For more information about how materialization works, including refresh schedules and query rewrite, see [Materialization for metric views](<../../27_Unity_Catalog/materialization/_index.md>).

## Additional resources

- [Use metric views with external BI tools](<../../27_Unity_Catalog/bi_tools.md>)
- [Unity Catalog semantics](<../../27_Unity_Catalog/uc_semantics.md>)
- [Create a metric view](<../../27_Unity_Catalog/create/_index.md>)
- [Advanced techniques for metric views](<../../27_Unity_Catalog/advanced_techniques/_index.md>)
