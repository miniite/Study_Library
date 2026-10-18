---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/visualizations/07_Generate_a_forecast"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard visualizations - Generate a forecast

[← Customize chart elements](<06_Customize_chart_elements.md>) · [overview ↑](<_index.md>) · section 7/7 of [Dashboard visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - On AI/BI dashboards, configure chart types, axes, colors, marker and shape encodings, line patterns, number formats, and rich-text titles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use **AI Forecast** ([Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types)) to apply predictive forecasting to line charts to visualize future trends and patterns. Your line chart must have a temporal date field on the x-axis and a single numeric field on the y-axis.

To create a chart with AI forecast:

- With your line chart selected, click the ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon to the right of **Forecast**.
- Click **Clone with AI Forecast** in the dialog that appears. A new line chart is created with forecasting applied.

To learn more about the function that generates the forecast, see [`ai_forecast` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_forecast).



### Faceting

Add a dimension to the **Facet** encoding to repeat a chart or counter for all values in that dimension, also known as trellis or small multiple charts. By default, subcharts share one range for each continuous axis so they're directly comparable. To add faceting:

1. Click the ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon in the **Facet** section of the visualization editor.
2. Use the drop-down menu to select a dimension field.

In the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu next to **Facet**, you can optionally set the number of rows and columns in the underlying grid. Values that overflow the grid scroll on the chart.

To scale a numeric axis to each subchart's own data instead of sharing one range, set its **Axis range** to **Per facet**. Categorical facet axes always show each subchart's own categories. See [Format axis settings](#format-axis).

You can also facet a counter. Adding a **Facet** dimension to a counter renders one counter tile per dimension value in the same grid. Because a counter has no axes, the axis-range options, including **Per facet**, don't apply. When the counter shows a sparkline, all tiles share one domain so the sparkline trends stay comparable across tiles.

![A bar chart faceted by product into four subcharts, each showing the daily count of records over time.](<../../_media/facet_7bbb84_5a26fa.png>)

**Configuration values**: For this example, the following values were set:

- Dataset: `samples.bakehouse.sales_transactions`
- X axis:
  - Field: `dateTime`
  - Transform: `Daily`
- Y axis:
  - Field: `COUNT(*)`
- Facet:
  - Field: `product`

## Other visualization types

To learn more about working with table visualizations, see [Table and pivot table visualizations](<../tables/_index.md>).

To learn more about working with map visualizations, see [Map visualizations](<../maps/_index.md>).
