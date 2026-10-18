---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/level_of_detail/03_Defining_expressions_at_a_coarser"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Level of detail (LOD) expressions - Defining expressions at a coarser level of detail

[← Defining expressions at a fixed level of detail](<02_Defining_expressions_at_a_fixed_le.md>) · [Examples →](<04_Examples.md>) · section 3/5 of [Level of detail (LOD) expressions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use level of detail expressions to control aggregation granularity independently of the grouping in your visualizations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/level-of-detail); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Expressions at a coarser level of detail compute an aggregate at a coarser granularity than the visualization granularity by excluding one or more dimensions from the visualization's grouping set. Such expressions are measures and are implemented using aggregate window functions with a `PARTITION BY` clause that uses `*` to represent all inherited partitions from the surrounding query.

### Syntax

```sql
<AGGREGATE_EXPRESSION> AGGREGATE OVER (
  PARTITION BY * EXCEPT (<field> [, ...])
)
```

In this syntax:

- `PARTITION BY *` represents all partitions inherited from the visualization's grouping
- `EXCEPT (<field> [, ...])` specifies the dimensions to exclude from those partitions

For more details, see [Aggregate window functions](<../custom_calculations/03_Define_calculations_over_a_window.md#aggregate-window-functions>).

Examples:

Exclude a single dimension:

```sql
SUM(Sales) AGGREGATE OVER (PARTITION BY * EXCEPT (Region))
```

Exclude multiple dimensions:

```sql
SUM(Sales) AGGREGATE OVER (PARTITION BY * EXCEPT (Region, Product))
```

Combine exclusions with partial aggregations:

```sql
SUM(Sales) AGGREGATE OVER (PARTITION BY * EXCEPT (Customer) ORDER BY Date TRAILING 7 DAY)
```

### When to use a coarser level of detail

Use coarser level of detail expressions when you need:

- **Dynamic groupings**: Calculate percentages or aggregates that adapt to visualization groupings (for example, percent of total for any selected dimension)
- **Filter-aware aggregations**: Calculate at a coarser granularity while respecting dashboard filters (except those on excluded dimensions)

### Example: Percent of total

The most common use case for coarser level of detail expressions is calculating a percent of total value. To calculate a percent of total sales by `Region`, but within a dynamic partition:

```sql
SUM(Sales) / (SUM(Sales) AGGREGATE OVER (PARTITION BY * EXCEPT (Region)))
```

This expression:

1. Computes total sales within the partitioning of the visualization, such as `Region` and `Product`.
2. Computes total sales within the partitioning of the visualization, excluding `Region` (aggregating across all `Product` values).
3. Divides the two to get a percentage representing the percentage of total sales that each `Region` contributes for each `Product`.

To exclude multiple dimensions:

```sql
SUM(Sales) / (SUM(Sales) AGGREGATE OVER (PARTITION BY * EXCEPT (Region, Product)))
```

This calculates the percentage of total sales on top of subtotals of `Region` and `Product` pairings.
