---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_calculations/03_Define_calculations_over_a_window"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are custom calculations? - Define calculations over a window

[← Create dynamic metrics with calculated measures](<02_Create_dynamic_metrics_with_calcul.md>) · [Create a custom calculation →](<04_Create_a_custom_calculation.md>) · section 3/8 of [What are custom calculations?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Learn how to create and use custom calculations with AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A common task in dashboard visualizations is to compute an aggregation across a range, such as the rolling sum of sales over the past seven days. Custom calculations support this functionality through window functions, which allow you to perform calculations across a set of rows (a "window") that are related to the current row.

AI/BI dashboards support two kinds of window functions:

- Scalar window functions, which aggregate over fixed groupings and behave as scalar functions. When used alone, they form calculated dimensions.
- Aggregate window functions, which aggregate over dynamic groupings and behave as aggregate functions. When used, they form calculated measures.

Window functions are also the foundation for [level of detail expressions](<../level_of_detail/_index.md>), which let you control aggregation granularity independently of your visualization's groupings.

### Scalar window functions

Scalar window functions use the `OVER` operator with optional `PARTITION BY` and `ORDER BY` clauses to compute aggregations across related rows before any visualization grouping has occurred. They aggregate over a static set of partitions defined in the window function itself, before being joined back to the untransformed underlying table as a dimension.

Example calculating total sales by region:

```sql
SUM(sales) OVER (PARTITION BY Region)
```

Example calculating cumulative sales per region:

```sql
SUM(sales) OVER (PARTITION BY Region ORDER BY Date RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
```

#### `OVER` syntax

```sql
<AGGREGATE_FUNCTION>(<column>) OVER (
  [PARTITION BY <dimensions>]
  [ORDER BY <column>]
  [ROWS|RANGE frame_specification]
)
```

See the [Window functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-window-functions) from the SQL language reference for more details.

### Aggregate window functions

Aggregate window functions use the `AGGREGATE OVER` operator to compute windowed aggregations after visualization grouping has been applied. The groups to aggregate over are automatically inherited from the visualization in which the expression is used. You can optionally use a `PARTITION BY` clause with `*` to represent all inherited partitions and exclude specific dimensions using the `EXCEPT` clause. The `ORDER BY` clause lets you partially aggregate the resulting partitions across adjacent rows, providing "windowing" functionality.

Using the same dataset as the previous example, the following expression computes the trailing seven-day average profit margin using the `AGGREGATE OVER` operator.

```sql
(
  (SUM(Price) - SUM(Cost)) / SUM(Price)
) AGGREGATE OVER (
  ORDER BY Date TRAILING 7 DAY
)
```

After creation, this measure can be applied in any visualization.

#### `AGGREGATE OVER` syntax

```sql
<AGGREGATE_EXPRESSION> AGGREGATE OVER (
  [PARTITION BY * [EXCEPT (<field> [, ...])]]
  [ORDER BY <field> <frame_specification>]
)
```

In this syntax:

- `PARTITION BY *` represents all partitions inherited from the visualization grouping
- `EXCEPT (<field> [, ...])` specifies the dimensions to exclude from the partition set
- Both `PARTITION BY` and `ORDER BY` clauses are optional, but an empty `AGGREGATE OVER ()` is not valid

The frame specification can be one of the following:

- `CURRENT`
- `CUMULATIVE`
- `ALL`
- `(TRAILING|LEADING) <number> <unit> [INCLUSIVE|EXCLUSIVE]`
  - `<number>` is a positive integer
  - `<unit>` is `DAY`, `MONTH`, or `YEAR`
  - The optional `INCLUSIVE` keyword includes the current row in the range. `EXCLUSIVE` excludes it. Defaults to `EXCLUSIVE`.
  - Example: `TRAILING 7 DAY INCLUSIVE` or `LEADING 1 MONTH`

You can optionally append an `OFFSET` clause to shift the entire range by a specified interval:

- `OFFSET <number> <unit>`
  - Accepts the same interval specifications as `TRAILING` and `LEADING`
  - Example: `TRAILING 7 DAY OFFSET -1 YEAR`

The following table identifies how the frame specification for aggregate over compares to the equivalent [SQL window frame](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-window-functions-frame) clause.

| Frame specification | Equivalent SQL window frame clause |
| --- | --- |
| `CURRENT` | `RANGE BETWEEN CURRENT ROW AND CURRENT ROW` |
| `ALL` | `RANGE BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` |
| `CUMULATIVE` | `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` |
| `TRAILING <number> <unit>` (`EXCLUSIVE`, default) | `RANGE BETWEEN <number> <unit> PRECEDING and 1 <unit> PRECEDING` |
| `TRAILING <number> <unit> INCLUSIVE` | `RANGE BETWEEN <number> <unit> PRECEDING and CURRENT ROW` |
| `LEADING <number> <unit>` (`EXCLUSIVE`, default) | `RANGE BETWEEN 1 <unit> FOLLOWING and <number> <unit> FOLLOWING` |
| `LEADING <number> <unit> INCLUSIVE` | `RANGE BETWEEN CURRENT ROW and <number> <unit> FOLLOWING` |

If the `ORDER BY` field is not grouped on in the visualization, `AGGREGATE OVER` takes the last row's aggregated value as the value to display for each group. This is equivalent to the "last" semi-additive behavior.

### `OVER` versus `AGGREGATE OVER`

The primary difference between `OVER` and `AGGREGATE OVER` is that `OVER` is a scalar function and `AGGREGATE OVER` is an aggregate function. `OVER` requires a `PARTITION BY` clause to define groups, while `AGGREGATE OVER` inherits its groups from the surrounding visualization and can incorporate data outside the current group.

**Use `OVER` syntax for**:

- Window calculations that need to be used in unaggregated contexts, like tables.
- Window calculations that must ignore all visualization groupings and filters.
- Aggregating at a [fixed level of detail](<../level_of_detail/_index.md>): Computing aggregations at a specific granularity using `PARTITION BY`.
- Using [ranking](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#ranking-window-functions) and [analytic](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-functions-builtin#analytic-window-functions) functions like `ROW_NUMBER`, `RANK`, `LAG`.

**Use `AGGREGATE OVER` syntax for**:

- Window calculations that may be used in a variety of grouping contexts, or need to incorporate data outside of the current group.
- Window calculations that respect visualization filters.
- Aggregating at a [coarser level of detail](<../level_of_detail/_index.md>) than the visualization: Excluding dimensions using `PARTITION BY * EXCEPT (...)`.
- Time-based ranges that are robust to missing rows: Moving windows with `TRAILING` or `LEADING`.

## Performance benefits

Custom calculations are optimized for performance. For small datasets (≤100,000 rows and ≤100MB), calculations run in the browser for faster responsiveness. Larger datasets are processed by the SQL warehouse. See [Dataset optimization and caching](<../caching.md>) for more details.
