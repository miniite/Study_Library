---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/visualizations/05_Format_numeric_values"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard visualizations - Format numeric values

[← Apply chart formatting](<04_Apply_chart_formatting.md>) · [Customize chart elements →](<06_Customize_chart_elements.md>) · section 5/7 of [Dashboard visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - On AI/BI dashboards, configure chart types, axes, colors, marker and shape encodings, line patterns, number formats, and rich-text titles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can format numbers for axis tick labels, data labels, and tooltips. To access formatting options:

1. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to **X Axis** or **Y Axis** in the chart configuration panel.
2. Click **Format** and choose from the following options:

- **Type:** None, Currency (**$**), Percentage (**%**)
- **Abbreviation:** None, Compact, Scientific
- **Decimal places:** Max, Exact, All, or a custom number of places
- **Group separator:** Optionally, include a comma or other separator.
- **Negative sign:** Choose how negative numbers are displayed. Select **-123.45** (default) for a standard minus sign, or select **(123.45)** to use accounting-style parentheses.

Note

Different currency formats are available. After selecting **Currency**, choose your preferred option from the drop-down menu.
