---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/advanced_techniques/03_Window_measures_Define_a_window_me"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Advanced techniques for metric views - Window measures - Define a window measure

[← Window measures - Add a window measure in the editor](<02_Window_measures_Add_a_window_measu.md>) · [Window measures - How `offset` shifts the window frame →](<04_Window_measures_How_offset_shifts.md>) · section 3/14 of [Advanced techniques for metric views](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/14)** - Build window measures for time-series calculations and compose measures from other measures in Unity Catalog metric views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques](https://learn.microsoft.com/en-us/azure/databricks/uc-semantics/metric-views/advanced-techniques); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A window measure includes the following required fields:

- **order**: The field that determines the ordering of the window.
- **range**: Defines the extent of the window. Supported values include `current`, `cumulative`, `trailing`, `leading`, and `all`. A `trailing` or `leading` range takes a time unit on a date or timestamp `order` field, such as `trailing 7 day`, or no unit at all on a consecutive integer `order` column, such as `trailing 3`. For full syntax and descriptions, see [Supported `range` values](<../yaml_reference/09_Window_measures.md#supported-range-values>). For details on the `inclusive` and `exclusive` modifiers on `trailing` and `leading`, see [Include or exclude the anchor row](#anchor-row).
- **semiadditive**: Specifies how to aggregate the measure when the order field is not included in the query's `GROUP BY`. Possible values: `first` and `last`.

A window measure also supports the following optional field:

- **offset**: Shifts the window frame backward or forward along the `order` field by a fixed amount. Use a dated offset such as `-12 month` on a date or timestamp `order` field for period-over-period measures such as month-over-month or year-over-year. Use a unitless numeric offset such as `-1` on a consecutive integer `order` column to compare along a business period that is not a calendar date. For syntax, supported units, and constraints, see [Window measures](<../yaml_reference/09_Window_measures.md#window-measures>).

You can also reference an integer parameter as the value of a window measure's `range` or `offset`, so a caller passes the window size in at query time. See [Pass a window size as a parameter](<../yaml_reference/_index.md>).
