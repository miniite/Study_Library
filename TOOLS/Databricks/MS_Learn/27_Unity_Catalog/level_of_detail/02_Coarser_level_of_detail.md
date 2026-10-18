---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/level_of_detail/02_Coarser_level_of_detail"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use level of detail (LOD) expressions in metric views - Coarser level of detail

[← What are level of detail expressions? + Fixed level of detail](<01_What_are_level_of_detail_expressio.md>) · [Finer level of detail →](<03_Finer_level_of_detail.md>) · section 2/3 of [Use level of detail (LOD) expressions in metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use level of detail expressions in metric views to control aggregation granularity independently of the fields in your query.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/level-of-detail); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A coarser level of detail expression aggregates at a coarser granularity than the query by excluding one or more fields from the partition. In metric views, coarser LOD expressions are implemented using [window measures](<../advanced_techniques/01_Window_measures.md#window-measures>) with the `all` range specification.

### When to use a coarser level of detail

Use coarser level of detail expressions when you need:

- **Dynamic groupings**: Aggregates that adapt to query groupings (for example, percent of total for any selected field).
- **Filter-aware aggregations**: Compute at a coarser granularity while respecting query-time filters.

### Syntax

For each field to exclude from the partition, define a window measure with `range: all`:

```yaml
measures:
  - name: <measure_name>
    expr: <AGGREGATE_EXPRESSION>
    window:
      - order: <field_to_exclude>
        range: all
        semiadditive: last
```

To exclude multiple fields, add an entry to the `window` array for each field.

### Example: percent of total sales

To calculate the percentage of total sales for each order priority:

```yaml
version: 1.1

source: samples.tpch.orders

fields:
  - name: order_priority
    expr: o_orderpriority

measures:
  - name: total_sales
    expr: SUM(o_totalprice)

  - name: all_priorities_sales
    expr: SUM(o_totalprice)
    window:
      - order: order_priority
        range: all
        semiadditive: last

  - name: pct_of_total_sales
    expr: SUM(o_totalprice) / MEASURE(all_priorities_sales)
```

In this example:

- `total_sales` aggregates at the query's grouping level.
- `all_priorities_sales` uses `range: all` to compute a grand total across all order priorities, ignoring the `order_priority` field in the query.
- `pct_of_total_sales` divides priority-level sales by the grand total to produce a percentage.
