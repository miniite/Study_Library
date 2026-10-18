---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tpch_example/08_Step_8_Query_your_metric_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: build a metric view with joins and data modeling - Step 8: Query your metric view

[← Review the complete definition](<07_Review_the_complete_definition.md>) · [What you learned →](<09_What_you_learned.md>) · section 8/9 of [Tutorial: build a metric view with joins and data modeling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Build a sales analytics metric view on the TPC-H dataset with snowflake joins, transformed fields, and composable, filtered, and window measures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/tpch-example); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Query the metric view using business-friendly syntax. The `MEASURE()` function aggregates a measure at the grain of the fields you select.

### Aggregate measures by dimension

This example aggregates measures across multiple fields. It returns total revenue, order count, and average order value by customer nation and market segment, ranked by highest revenue first:

```sql
SELECT
  customer_nation,
  market_segment,
  MEASURE(total_revenue) AS total_revenue,
  MEASURE(order_count) AS order_count,
  MEASURE(avg_order_value) AS avg_order_value
FROM catalog.schema.tpch_sales_analytics
GROUP BY customer_nation, market_segment
ORDER BY total_revenue DESC;
```

### Analyze a monthly trend

This example combines a time field with measures to track a trend. It returns total revenue and open order revenue (backlog) by month and order status:

```sql
SELECT
  order_month,
  order_status,
  MEASURE(total_revenue) AS total_revenue,
  MEASURE(open_order_revenue) AS open_order_revenue
FROM catalog.schema.tpch_sales_analytics
GROUP BY order_month, order_status
ORDER BY order_month;
```

### Pass a parameter value

Because the metric view defines a parameter, you can call it as a table-valued function and pass a value at query time. The following query applies a 10% discount. Because `discount` has a default of `0`, queries that omit the argument return undiscounted revenue:

```sql
SELECT
  customer_nation,
  MEASURE(total_revenue) AS total_revenue,
  MEASURE(discounted_revenue) AS discounted_revenue
FROM catalog.schema.tpch_sales_analytics(discount => 0.1)
GROUP BY customer_nation
ORDER BY discounted_revenue DESC;
```
