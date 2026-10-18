---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/advanced_techniques/13_Window_measures_Query_a_window_mea"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced techniques for metric views - Window measures - Query a window measure

[← Window measures - Semiadditive measure example](<12_Window_measures_Semiadditive_measu.md>) · [Composability →](<14_Composability.md>) · section 13/14 of [Advanced techniques for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/14)** - Build window measures for time-series calculations and compose measures from other measures in Unity Catalog metric views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can query a metric view with a window measure like any other metric view. A window measure is computed along its `order` field, so a query that breaks results down over time must reference that field, either directly or through a date hierarchy field defined on it. When the query doesn't reference the order field, the `semiadditive` keyword determines the value returned, as described in [Semiadditive measure example](#semiadditive-example).

The following example groups a window measure by `state` and by a month expression over the order field `date`:

```sql
SELECT
   state,
   DATE_TRUNC('month', date),
   MEASURE(t7d_customers) as m
FROM my_metric_view
WHERE date >= DATE'2024-06-01'
GROUP BY ALL
```

#### Group by a date hierarchy field

A date hierarchy rolls the order field up to coarser grains, such as week, month, or year. Define each level as a field over the order field by name, not over the underlying source column:

```yaml
fields:
  - name: date
    expr: o_orderdate
  # Date hierarchy: each level is defined on the order field `date`,
  # not on the underlying o_orderdate column.
  - name: month
    expr: DATE_TRUNC('MONTH', date)
  - name: year
    expr: DATE_TRUNC('year', date)
```

Grouping a window measure by a hierarchy level returns the measure at that grain. Assuming the period-to-date example is created as `ytd_metric_view` as it is in the [Period-to-date measure example](#period-to-date-example), the following query returns the YTD value as of the last date in each month:

```sql
SELECT month, MEASURE(ytd_sales) AS ytd_sales
FROM ytd_metric_view
GROUP BY month
ORDER BY month;
```

Warning

Defining a hierarchy level on the underlying source column, such as `DATE_TRUNC('MONTH', o_orderdate)`, breaks its link to the order field `date`, even though the expressions look equivalent. Grouping a window measure by such a field returns incorrect results.
