---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tpch_example/09_What_you_learned"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: build a metric view with joins and data modeling - What you learned

[← Step 8: Query your metric view](<08_Step_8_Query_your_metric_view.md>) · [overview ↑](<_index.md>) · section 9/9 of [Tutorial: build a metric view with joins and data modeling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Build a sales analytics metric view on the TPC-H dataset with snowflake joins, transformed fields, and composable, filtered, and window measures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You built a metric view that demonstrates:

| Feature | Example |
| --- | --- |
| [Snowflake schema joins](#source-and-joins) | Orders to customer to nation (nested many-to-one joins) |
| [Time fields](#fields) | Date, month, year granularity |
| [Transformed fields](#fields) | `CASE` statements, `SPLIT` functions |
| [Simple measures](#measures) | `COUNT`, `SUM` |
| [Composability](#measures) | `avg_order_value` and `revenue_per_customer` reference earlier-defined measures using `MEASURE()` |
| [Filtered measures](#measures) | `FILTER (WHERE ...)` for conditional aggregations |
| [Window measures](#measures) | Rolling 7-day customer count using `trailing 7 day` |
| [Parameters](#parameters) | `discount` parameter applied in the `discounted_revenue` measure |
| [Agent metadata](#agent-metadata) | `display_name`, `format`, `synonyms` on fields and measures |

## Additional resources

- [Window measures](<../advanced_techniques/01_Window_measures.md#window-measures>) to calculate rolling averages and year-to-date totals.
- [Materialization for metric views](<../materialization/_index.md>) to improve query performance for large datasets.
- [Use metric views](<../../16_Business_intelligence/datasets/02_Add_a_SQL_dataset.md#use-metric-views>) to use your metric view in AI/BI dashboards.
