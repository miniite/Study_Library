---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/advanced_techniques/11_Window_measures_Period_to_date_mea"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced techniques for metric views - Window measures - Period-to-date measure example

[← Window measures - Cumulative (running) total measure example](<10_Window_measures_Cumulative_running.md>) · [Window measures - Semiadditive measure example →](<12_Window_measures_Semiadditive_measu.md>) · section 11/14 of [Advanced techniques for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/14)** - Build window measures for time-series calculations and compose measures from other measures in Unity Catalog metric views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example calculates year-to-date (YTD) sales revenue. This measure shows the cumulative revenue generated from January 1st of each year up to the current date, resetting at the beginning of each new year.

```yaml
version: 1.1

source: samples.tpch.orders
filter: o_orderdate > DATE'1997-01-01'

fields:
  - name: date
    expr: o_orderdate
  - name: month
    expr: DATE_TRUNC('MONTH', date)
  - name: year
    expr: DATE_TRUNC('year', date)
measures:
  - name: ytd_sales
    expr: SUM(o_totalprice)
    window:
      - order: date
        range: cumulative
        semiadditive: last
      - order: year
        range: current
        semiadditive: last
```

For this example, the following configuration applies:

- The example uses two window specifications: one for the cumulative sum over the `date` field and another to limit the sum to the `current` year.
- The `year` field restricts the cumulative sum so that it resets at the beginning of each new year.
- The `month` and `year` fields form a date hierarchy on the order field `date`: each is defined on the `date` field by name, not on the underlying `o_orderdate` column, so queries can group this measure by them. See [Group by a date hierarchy field](#date-hierarchy).
