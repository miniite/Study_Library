---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/level_of_detail/01_What_are_level_of_detail_expressio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use level of detail (LOD) expressions in metric views - What are level of detail expressions? + Fixed level of detail

[← overview](<_index.md>) · [Coarser level of detail →](<02_Coarser_level_of_detail.md>) · section 1/3 of [Use level of detail (LOD) expressions in metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Use level of detail expressions in metric views to control aggregation granularity independently of the fields in your query.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What are level of detail expressions?

Level of detail expressions enable you to specify exactly which fields to use when calculating an aggregate, regardless of the fields present in your query. This gives you fine-grained control over the scope of your calculations.

There are three types of level of detail expressions:

- **Fixed level of detail**: Aggregate over a pre-defined set of fields specified in the expression itself, ignoring other fields in the query.
- **Coarser level of detail**: Aggregate at a coarser granularity than the query by excluding specific fields from the grouping.
- **Finer level of detail**: Aggregate at a finer granularity than the query by including additional fields, then reaggregate the result back to the query's grain.

A fixed level of detail expression computes an aggregate at a granularity that you define, ignoring the fields in your query. In metric views, fixed LOD expressions are defined directly in the `expr` field of a column definition using SQL window functions with `PARTITION BY` clauses.

### When to use a fixed level of detail

Use fixed level of detail expressions when you need the following:

- **No dependency on query groupings**: Metrics with static partitioning across all uses.
- **Dataset-level aggregates**: Global aggregates compared with row-level groupings (for example, percent of total sales by priority).
- **Multi-level hierarchies**: Detail-level and rollup-level metrics available in the same metric view.

### Syntax

Fixed LOD expressions use [SQL window functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-window-functions) to compute aggregates at a defined granularity. Place the window function directly in the `expr` field of a field definition:

```yaml
fields:
  - name: <lod_name>
    expr: <AGGREGATE_FUNCTION>(<column>) OVER (PARTITION BY <dim1>, <dim2>, ...)
```

To aggregate over the entire dataset, omit the `PARTITION BY` clause and leave empty parentheses after `OVER`.

### Example: total sales by order priority

Suppose you want to define a metric view where each order's sales can be compared alongside the total sales for its priority group. The following example computes `priority_total_price` in the source query and exposes it as an identity field:

```yaml
version: 1.1

source: samples.tpch.orders

fields:
  - name: order_priority
    expr: o_orderpriority
  - name: order_date
    expr: o_orderdate
  - name: priority_total_price
    expr: SUM(o_totalprice) OVER (PARTITION BY o_orderpriority)

measures:
  - name: total_sales
    expr: SUM(o_totalprice)

  - name: pct_of_priority_total
    expr: SUM(o_totalprice) / ANY_VALUE(priority_total_price)
```

The `priority_total_price` field defines the fixed total for each priority group directly in its `expr` field. The `pct_of_priority_total` measure divides individual order sales by that fixed total to produce a percentage, regardless of how the query groups results.

Note

When referencing a fixed level of detail field in a measure expression, wrap it in an aggregate function. Use `ANY_VALUE` when the value is constant within a group, as in the previous example.

Create the metric view using SQL

To create this metric view outside Catalog Explorer, wrap the YAML in `CREATE OR REPLACE VIEW ... WITH METRICS LANGUAGE YAML AS` and place the definition between the `$$` delimiters:

```sql
CREATE OR REPLACE VIEW catalog.schema.sales_by_priority WITH METRICS LANGUAGE YAML AS
$$
  version: 1.1

  source: samples.tpch.orders

  fields:
    - name: order_priority
      expr: o_orderpriority
    - name: order_date
      expr: o_orderdate
    - name: priority_total_price
      expr: SUM(o_totalprice) OVER (PARTITION BY o_orderpriority)

  measures:
    - name: total_sales
      expr: SUM(o_totalprice)

    - name: pct_of_priority_total
      expr: SUM(o_totalprice) / ANY_VALUE(priority_total_price)
$$
```

The coarser level of detail example on this page follows the same pattern.

### Filtering on fixed level of detail expressions

Fixed level of detail expressions are computed before any query-time filters are applied. To apply a filter to a fixed LOD calculation, include the filter condition within the window function expression using a `CASE` statement or a `FILTER` clause.
