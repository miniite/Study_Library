---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/advanced_techniques/12_Window_measures_Semiadditive_measu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced techniques for metric views - Window measures - Semiadditive measure example

[← Window measures - Period-to-date measure example](<11_Window_measures_Period_to_date_mea.md>) · [Window measures - Query a window measure →](<13_Window_measures_Query_a_window_mea.md>) · section 12/14 of [Advanced techniques for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/14)** - Build window measures for time-series calculations and compose measures from other measures in Unity Catalog metric views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example calculates account balances, which must not be summed across dates (you can't add Monday's balance to Tuesday's balance to get total balance). Instead, when aggregating across multiple days, the measure returns the most recent balance. However, the measure can still be summed across customers to show total balance across all accounts on a given day.

```yaml
version: 1.1

fields:
  - name: date
    expr: date
  - name: customer
    expr: customer_id

measures:
  - name: semiadditive_balance
    expr: SUM(balance)
    window:
      - order: date
        range: current
        semiadditive: last
```

For this example, the following configuration applies:

- `order: date` orders the window chronologically.
- `range: current` restricts the window to a single day with no aggregation across days.
- `semiadditive: last` returns the most recent balance when aggregating over multiple days.

Note

This window measure still sums over all customers to get the overall balance per day.
