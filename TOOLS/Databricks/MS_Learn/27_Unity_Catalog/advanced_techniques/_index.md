---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/advanced_techniques"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced techniques for metric views

**Learn page, split into 14 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques)

<!-- explainer:start -->
> **From Microsoft Learn** - Build window measures for time-series calculations and compose measures from other measures in Unity Catalog metric views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Advanced techniques for metric views let you express complex business logic and reuse definitions across your semantic layer. This page explains two such techniques:

- **Window measures**: for time-series calculations such as moving averages, running totals, and period-over-period changes.
- **Composability**: for building complex measures by referencing other measures rather than rewriting their logic.

This page assumes familiarity with basic metric view modeling concepts. See [Model metric views](<../basic_modeling/_index.md>).

Note

The examples on this page use the TPC-H sample dataset, which models a wholesale supply chain. For more information about the TPC-H dataset, see [tpch](<../../06_Data_guides/databricks_datasets.md#tpch>). For an end-to-end tutorial using this dataset with metric views, see [Tutorial: build a metric view with joins and data modeling](<../tpch_example/_index.md>).

## Sections (read in order)

1. [Window measures](<01_Window_measures.md>)
2. [Window measures - Add a window measure in the editor](<02_Window_measures_Add_a_window_measu.md>)
3. [Window measures - Define a window measure](<03_Window_measures_Define_a_window_me.md>)
4. [Window measures - How `offset` shifts the window frame](<04_Window_measures_How_offset_shifts.md>)
5. [Window measures - Include or exclude the anchor row](<05_Window_measures_Include_or_exclude.md>)
6. [Window measures - Trailing, moving, or leading window measure example](<06_Window_measures_Trailing_moving_or.md>)
7. [Window measures - Period-over-period window measure example](<07_Window_measures_Period_over_period.md>)
8. [Window measures - Year-over-year window measure example using `offset`](<08_Window_measures_Year_over_year_win.md>)
9. [Window measures - Window measures on a numeric index column](<09_Window_measures_Window_measures_on.md>)
10. [Window measures - Cumulative (running) total measure example](<10_Window_measures_Cumulative_running.md>)
11. [Window measures - Period-to-date measure example](<11_Window_measures_Period_to_date_mea.md>)
12. [Window measures - Semiadditive measure example](<12_Window_measures_Semiadditive_measu.md>)
13. [Window measures - Query a window measure](<13_Window_measures_Query_a_window_mea.md>)
14. [Composability](<14_Composability.md>)
