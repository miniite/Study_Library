---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/level_of_detail/03_Finer_level_of_detail"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use level of detail (LOD) expressions in metric views - Finer level of detail

[← Coarser level of detail](<02_Coarser_level_of_detail.md>) · [overview ↑](<_index.md>) · section 3/3 of [Use level of detail (LOD) expressions in metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Use level of detail expressions in metric views to control aggregation granularity independently of the fields in your query.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A finer level of detail expression computes an aggregate at a finer granularity than your query, then reaggregates the result back to the query's grain. The inner aggregate is evaluated at the query's fields plus one or more additional fields that you include, and an outer aggregate rolls those values back up. In metric views, finer LOD expressions are measures that use a `partition` block with an `include` list and an `outer_aggregate` function.

### When to use a finer level of detail

Use finer level of detail expressions when you need:

- **Aggregations of aggregations**: Calculate a per-entity aggregate, such as total revenue per customer, and then summarize it, such as the average across customers, at the query's grain.
- **Grain-independent summaries**: Compute the inner metric at a finer grain than the query and roll it up automatically as the query grain changes.

### Syntax

Define a measure with a `partition` block. The `partition` block adds fields to the query's grain for the inner aggregate and specifies the aggregate that rolls the result back up:

```yaml
measures:
  - name: <measure_name>
    expr: <INNER_AGGREGATE_EXPRESSION>
    partition:
      include: [<field1>, <field2>, ...]
      outer_aggregate: <AGGREGATE_FUNCTION>
```

In this syntax:

- `expr` is the inner aggregate. It's evaluated at the query's grain plus the fields in `include`.
- `include` lists one or more fields to add to the query's grain when computing the inner aggregate. Each entry must be a field defined in the metric view.
- `outer_aggregate` is the aggregate function that rolls the inner results back up to the query's grain.

Note

The `outer_aggregate` must be a single-argument aggregate function: `SUM`, `AVG`, `MIN`, `MAX`, `COUNT`, or `MEDIAN`. `COUNT(DISTINCT ...)` and multi-argument functions such as `PERCENTILE` aren't supported as the outer aggregate, though you can use them in `expr`. A finer level of detail measure can't also use a `window` block, and it can't reference another finer or window measure.

### Example: average revenue per customer

Suppose you want the average revenue per customer, summarized at whatever grain your query uses, such as order priority. Compute total revenue per customer as the inner aggregate, then average across customers with the outer aggregate:

```yaml
version: 1.1

source: samples.tpch.orders

fields:
  - name: order_priority
    expr: o_orderpriority
  - name: customer
    expr: o_custkey

measures:
  - name: total_revenue
    expr: SUM(o_totalprice)

  - name: avg_revenue_per_customer
    expr: SUM(o_totalprice)
    partition:
      include: [customer]
      outer_aggregate: AVG
```

In this example:

- `total_revenue` aggregates at the query's grouping level.
- `avg_revenue_per_customer` computes `SUM(o_totalprice)` at the (`order_priority`, `customer`) grain, giving each customer's total revenue within a priority, then uses `outer_aggregate: AVG` to average those per-customer totals back up to the query's grain.

Query the measure like any other measure. The `include` fields are added to the query's grain only while the inner aggregate is computed:

```sql
SELECT order_priority, MEASURE(avg_revenue_per_customer)
FROM catalog.schema.orders_mv
GROUP BY order_priority
```

Each row returns the average per-customer revenue for that order priority.

## Additional resources

- [Window measures](<../advanced_techniques/01_Window_measures.md#window-measures>): The underlying mechanism for coarser level of detail expressions in metric views.
- [Unity Catalog metric views](<../metric_views.md>): Overview of metric view components and modeling patterns.
- [Level of detail (LOD) expressions](<../../16_Business_intelligence/level_of_detail/_index.md>): LOD expressions in AI/BI dashboards.
