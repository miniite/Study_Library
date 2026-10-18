---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/advanced_techniques/14_Composability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced techniques for metric views - Composability

[← Window measures - Query a window measure](<13_Window_measures_Query_a_window_mea.md>) · [overview ↑](<_index.md>) · section 14/14 of [Advanced techniques for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/14)** - Build window measures for time-series calculations and compose measures from other measures in Unity Catalog metric views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metric views are composable. You can build new fields and measures that reference existing ones rather than rewriting logic from scratch. This reduces duplication and makes complex metric definitions easier to maintain.

Composability works at two levels: within a single metric view, and across metric views when one metric view is used as the source for another.

Composability supports the following reference patterns:

- Earlier fields in new fields.
- Fields and earlier measures in new measures.
- Fields from metric views used as source in new fields.
- Fields and measures from metric views used as source in new measures.

### Define measures with composability

In the `measures` section, you can reference measures from the source metric view or measures defined earlier in the same metric view. This approach improves consistency, auditability, and maintenance of your semantic layer.

| Measure type | Description | Example |
| --- | --- | --- |
| Atomic | A simple, direct aggregation on a source column. These form the building blocks. | `SUM(o_totalprice)` |
| Composed | An expression that mathematically combines one or more other measures using the `MEASURE()` function. | `MEASURE(total_revenue) / MEASURE(order_count)` |

#### Example: Average order value (AOV)

The following example defines Average Order Value (AOV) using two atomic measures: `total_revenue` (sum of order prices) and `order_count` (number of orders). The `avg_order_value` measure references both atomic measures.

```yaml
version: 1.1

source: samples.tpch.orders

measures:
  # Total Revenue
  - name: total_revenue
    expr: SUM(o_totalprice)

  # Order Count
  - name: order_count
    expr: COUNT(1)

  # Composed Measure: Average Order Value (AOV)
  - name: avg_order_value
    # Defines AOV as Total Revenue divided by Order Count
    expr: MEASURE(total_revenue) / MEASURE(order_count)
```

If the `total_revenue` definition changes (for example, to exclude tax), `avg_order_value` automatically uses the updated definition.

### Composability with conditional logic

You can use composability to create complex ratios, conditional percentages, and growth rates without relying on window functions for simple period-over-period calculations.

#### Example: Fulfillment rate

The following example calculates fulfillment rate: the percentage of orders with status `'F'` (fulfilled). The measure divides fulfilled orders by total orders.

```yaml
version: 1.1

source: samples.tpch.orders

measures:
  # Total Orders (denominator)
  - name: total_orders
    expr: COUNT(1)

  # Fulfilled Orders (numerator)
  - name: fulfilled_orders
    expr: COUNT(1) FILTER (WHERE o_orderstatus = 'F')

  # Composed Measure: Fulfillment Rate (Ratio)
  - name: fulfillment_rate
    expr: MEASURE(fulfilled_orders) / MEASURE(total_orders)
    format:
      type: percentage
```

### Best practices for composability

1. **Define atomic measures first**: Establish fundamental measures (`SUM`, `COUNT`, `AVG`) before defining measures that reference them.
2. **Use `MEASURE()` for references**: Use the `MEASURE()` function when referencing another measure in an `expr`. Don't repeat aggregation logic manually. For example, avoid `SUM(a) / COUNT(b)` if measures for both values already exist.
3. **Prioritize readability**: Compose measures using clear mathematical formulas. For example, `MEASURE(gross_profit) / MEASURE(total_revenue)` is clearer than a single complex SQL expression.
4. **Add semantic metadata**: Use semantic metadata to format composed measures (for example, percentages or currency) for downstream tools. See [Agent metadata in metric views](<../agent_metadata/_index.md>).

## Additional resources

- [Model metric views](<../basic_modeling/_index.md>)
- [Agent metadata in metric views](<../agent_metadata/_index.md>)
- [Materialization for metric views](<../materialization/_index.md>)
- [Metric view YAML syntax reference](<../yaml_reference/_index.md>)
