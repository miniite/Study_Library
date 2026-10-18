---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/advanced_techniques/09_Window_measures_Window_measures_on"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced techniques for metric views - Window measures - Window measures on a numeric index column

[← Window measures - Year-over-year window measure example using `offset`](<08_Window_measures_Year_over_year_win.md>) · [Window measures - Cumulative (running) total measure example →](<10_Window_measures_Cumulative_running.md>) · section 9/14 of [Advanced techniques for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/14)** - Build window measures for time-series calculations and compose measures from other measures in Unity Catalog metric views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Requires Databricks Runtime 19 or above and YAML specification version 1.1 or above.

A dated `offset` such as `-12 month` steps along a date or timestamp column. A date column no longer fits when your comparison axis is a business period that is not a calendar date. Fiscal weeks, ISO weeks, and 4-4-5 accounting periods are all examples. Instead, order a window measure on an integral **index column** and apply a unitless numeric `offset` or `range`. A numeric offset does integer arithmetic on the index, so `offset: -1` means the previous position in the sequence, and `range: trailing 3` means the last three positions.

A numeric offset or range returns the correct result only when the `order` column meets all of the following requirements. Only the first requirement is validated at query time. A column that breaks either of the other two returns wrong numbers rather than an error, so verify them yourself:

- **Integral**: The column is a `TINYINT`, `SMALLINT`, `INT`, or `BIGINT`. `DATE`, `TIMESTAMP`, `DECIMAL`, `DOUBLE`, and `STRING` columns are not valid index columns. To compare along a date, use a dated `offset` instead. See [How `offset` shifts the window frame](#offset).
- **Monotonic and consecutive (dense)**: The value increases by exactly 1 from each real period to the next, including across the year or quarter boundary. A gap or a repeated value makes `offset: -1` skip or double-count a period. A raw label, such as a `fiscal_week` that resets to 1 each year, is not a valid index on its own.
- **Matched to the comparison grain**: The offset or range steps in the grain of the index. On a month index, `offset: -1` is the previous month, and `range: trailing 3` is the last three months. For a coarser comparison, such as year-over-year, order a separate measure on a year index or use a same-position-prior-cycle measure. Don't reuse a finer (month) index and group up. See [Same position in a prior cycle (two window specs, no index)](#same-position-prior-cycle).

#### Get an index column

You can name a pre-computed index column from the source, or derive one in the metric view. The recipe depends on the calendar shape:

| Calendar shape | Index recipe |
| --- | --- |
| Uniform periods per parent (12 months per year, 4 quarters per year) | `expr: year * 12 + month` (months) or `expr: year * 4 + quarter` (quarters). This is exact and needs no extra table. |
| Variable periods per parent (ISO 52- or 53-week, 4-4-5 at week grain) | Use a calendar lookup table that maps `(year, period)` to a dense integer. A naive `year * 53 + week` drifts on 52-week years. |
| String key (`'YYYYPP'`, `'YYYY-Www'`) | Parse the string to integers first, then apply one of the recipes above. |

#### Align the dimensions the index depends on

Give a `range: all` order spec to every metric view field that the index is computed from, such as `order_year` and `order_month` for `month_index = order_year * 12 + order_month`. This applies whether the index is derived in the metric view or pre-calculated upstream as a bare column. The `range: all` spec makes those fields ignored during window construction, as intended, when a query groups or filters on them.

These specs are not optional. Without them, a query that groups on `order_year` or `order_month` partitions the window by those fields, which confines the shifted frame to a single period, and the comparison measure comes back `NULL`.

Every other field gets no `range: all` spec. A field that is independent of the index, such as `region`, groups normally, and the window partitions per value.

#### Consecutive comparison or rolling window (index plus numeric range)

Use an index with a numeric offset or range when "adjacent in the sequence" is what you mean, such as the previous period, a rolling *N* periods, or period-to-date. Order on the index, apply a numeric offset or range, and add a `range: all` spec for each calendar column the index depends on. In the following example, the index depends on `order_year` and `order_month`:

```yaml
version: 1.1
source: samples.tpch.orders

fields:
  - name: order_year
    expr: YEAR(o_orderdate) # INT breakdown column
  - name: order_month
    expr: MONTH(o_orderdate) # INT breakdown column
  - name: month_index # consecutive monotonic index across years
    expr: order_year * 12 + order_month

measures:
  - name: monthly_sales
    expr: SUM(o_totalprice)
    window:
      - order: order_year # breakdown, so range: all keeps GROUP BY order_year working
        range: all
        semiadditive: last
      - order: order_month # breakdown
        range: all
        semiadditive: last
      - order: month_index # the axis you compare along
        range: current
        semiadditive: last

  - name: monthly_sales_prev # previous month: same specs plus a unitless offset of -1 on the index
    expr: SUM(o_totalprice)
    window:
      - order: order_year
        range: all
        semiadditive: last
      - order: order_month
        range: all
        semiadditive: last
      - order: month_index
        range: current
        offset: -1 # one position back, crosses the year boundary correctly
        semiadditive: last

  - name: sales_trailing_3mo # rolling 3 months: unitless range on the index
    expr: SUM(o_totalprice)
    window:
      - order: order_year
        range: all
        semiadditive: last
      - order: order_month
        range: all
        semiadditive: last
      - order: month_index
        range: trailing 3 # the three index positions before the current month
        semiadditive: last

  - name: mom_pct_change
    expr: (MEASURE(monthly_sales) - MEASURE(monthly_sales_prev))
      / NULLIF(MEASURE(monthly_sales_prev), 0) * 100
```

For this example, the following configuration applies:

- `month_index` is a consecutive monotonic index that increases by 1 each month across year boundaries.
- `monthly_sales` orders on the index with `range: current` and gives the `order_year` and `order_month` breakdown columns a `range: all` spec so that grouping by them works.
- `monthly_sales_prev` adds `offset: -1` on the index to look back one month, which crosses the year boundary correctly.
- `sales_trailing_3mo` uses the unitless range `trailing 3` to sum three index positions. Because the index is consecutive, three positions is three months, with no time-unit arithmetic involved. This assumes every month in the range has a source row. If a month is missing, the window no longer maps cleanly to three calendar months, so densify the source to a complete set of periods when gaps are possible. The range defaults to `exclusive`, so it covers the three months before the current one. Add `inclusive` to include the current month instead.
- `mom_pct_change` composes the base and shifted measures. Using `NULLIF` avoids divide-by-zero errors when the prior value is zero.

Query the measure by grouping on the aligned breakdown columns, not the raw index:

```sql
SELECT
  order_year,
  order_month,
  MEASURE(monthly_sales),
  MEASURE(monthly_sales_prev),
  MEASURE(sales_trailing_3mo),
  MEASURE(mom_pct_change)
FROM catalog.schema.monthly_sales_mv
GROUP BY ALL
```

#### Same position in a prior cycle (two window specs, no index)

A comparison such as "the same month last year" is aligned by position, not by absolute distance, so it needs no index column. Use two window specs: one shifts the parent cycle, and one holds the inner position.

```yaml
version: 1.1
source: samples.tpch.orders

fields:
  - name: order_year
    expr: YEAR(o_orderdate)
  - name: order_month
    expr: MONTH(o_orderdate)

measures:
  - name: monthly_sales
    expr: SUM(o_totalprice)

  - name: monthly_sales_py # same month, prior year
    expr: SUM(o_totalprice)
    window:
      - order: order_year # shift the year coordinate
        range: current
        offset: -1
        semiadditive: last
      - order: order_month # hold the month fixed
        range: current
        semiadditive: last

  - name: yoy_pct_change
    expr: (MEASURE(monthly_sales) - MEASURE(monthly_sales_py))
      / NULLIF(MEASURE(monthly_sales_py), 0) * 100
```

For this example, the following configuration applies:

- `monthly_sales_py` uses two window specs. The `order_year` spec shifts the year coordinate back by one with `offset: -1`, and the `order_month` spec holds the month fixed with `range: current`.
- The comparison aligns by position, so it needs no index column.
- `yoy_pct_change` composes the two measures to express the percentage change.
