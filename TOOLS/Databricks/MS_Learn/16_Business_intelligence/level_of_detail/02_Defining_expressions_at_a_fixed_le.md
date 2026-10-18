---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/level_of_detail/02_Defining_expressions_at_a_fixed_le"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Level of detail (LOD) expressions - Defining expressions at a fixed level of detail

[← What are level of detail expressions?](<01_What_are_level_of_detail_expressio.md>) · [Defining expressions at a coarser level of detail →](<03_Defining_expressions_at_a_coarser.md>) · section 2/5 of [Level of detail (LOD) expressions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use level of detail expressions to control aggregation granularity independently of the grouping in your visualizations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A fixed level of detail expression computes an aggregate at the granularity that you define, ignoring the dimensions in your visualization. Fixed level of detail expressions are dimensions, and are implemented using scalar window functions with `PARTITION BY` clauses.

### Syntax

```sql
<AGGREGATE_FUNCTION>(<column>) OVER (PARTITION BY <dimension1>, <dimension2>, ...)
```

To aggregate over the entire dataset, omit the `PARTITION BY` clause and leave empty parentheses after `OVER`.

### When to use a fixed level of detail

Use fixed level of detail expressions when you need:

- **No dependency on visualization groupings**: Metrics that have static partitioning across all uses.
- **Dataset-level aggregates**: Global aggregates compared with other row levels or groupings (for example, percent of total sales by region).
- **Multi-level hierarchies**: Detail-level and rollup-level metrics in the same visualization.

### Example: Regional sales totals

Suppose you have a sales dataset and want to show each product's sales alongside the total sales for its region. Here's sample data:

| Region | Product | Sales |
| --- | --- | --- |
| West | Laptop | 5000 |
| West | Mouse | 500 |
| East | Laptop | 6000 |
| East | Monitor | 3000 |

To calculate total sales by region, use:

```sql
SUM(Sales) OVER (PARTITION BY Region)
```

Result:

| Region | Product | Sales | Region Total |
| --- | --- | --- | --- |
| West | Laptop | 5000 | 5500 |
| West | Mouse | 500 | 5500 |
| East | Laptop | 6000 | 9000 |
| East | Monitor | 3000 | 9000 |

Each row shows the individual product sales and the fixed total for its region. The region total remains constant regardless of how you filter or group by product.

### Example: Percent of total

Fixed level of detail expressions can be composed into more complex expressions, including calculated measures performing "percentage of total" calculations. To do this, you can reference fixed level of detail expressions within a measure expression to be dynamic to visualization groupings.

For example, we can first define `total_sales` as a fixed level of detail expression as a standalone calculation operating over the whole dataset:

```sql
SUM(sales) OVER ()
```

Then we can reference the fixed level of detail expression in a calculated measure definition:

```sql
SUM(Sales) / ANY_VALUE(total_sales)
```

The above expression can be used as a measure in visualizations that group by any dimension, such as Product, to show the percent of total sales from each distinct Product.

Note

A fixed level of detail expression needs to be wrapped in an aggregate function to be used in a measure calculation. If the result of the fixed level of detail expression is expected to be constant and repeated within rows of a group, a function like `ANY_VALUE` can be used to return a single value from the aggregated results, as seen in the above example.

### Filtering on fixed level of detail expressions

Since fixed level of detail expressions are computed before visualization groupings and filters are applied, if you want them to be affected by dynamic filters on your dashboard, you must define such filters as parameters that affect the underlying SQL dataset text. See [Work with dashboard parameters](<../parameters/_index.md>) for more details on dashboard parameters.
