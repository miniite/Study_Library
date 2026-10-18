---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/filters/06_Apply_cross_filtering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard filters - Apply cross-filtering

[← Access and set filter values in the URL](<05_Access_and_set_filter_values_in_th.md>) · [Ignore filters for a widget →](<07_Ignore_filters_for_a_widget.md>) · section 6/8 of [Use dashboard filters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to use filter widgets on dashboards to focus on selected dataset fields and parameters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you explore a dashboard, you might notice specific trends or values that you want to investigate further. Cross-filtering allows viewers to filter dashboard data by interacting directly with visualizations. This helps explore data that existing filters might not capture, and is useful for exploring patterns, outliers, or specific segments without manually editing filter controls.



You can use cross-filtering to:

- Focus on specific data segments by selecting values in one or more charts.
- Drill into hierarchical data by clicking aggregated values. For example, click a year in a bar chart to filter other visualizations by that year. Then click a month or week to continue narrowing the scope.

Cross-filtering is automatically applied to supported visualizations that use the same dataset. When you cross-filter on a [faceted chart](<../visualizations/07_Generate_a_forecast.md#faceting>), the filter includes the facet field.

The following chart types support cross-filtering:

- Bar
- Box chart
- Choropleth map
- Funnel
- Heatmap
- Histogram
- Pie
- Pivot table
- Point map
- Scatter
- Table
- Waterfall

A custom visualization built with Vega-Lite can also act as a cross-filter source. See [Filter other widgets on selection](<../custom_visualizations/_index.md>).

When you apply a filter by selecting a chart element, all other visualizations based on the same dataset automatically update to reflect the filtered data. You can select a chart element by clicking a data point, such as a bar or cell, or by clicking an item in the visualization's legend to filter by that series.

### Filter related visualizations

To explore data using cross-filtering:

1. Select a value in a visualization by doing one of the following:
   - Click a data point, such as a bar in a bar chart or a cell in a heatmap.
   - Click an item in the visualization's legend to filter by that series.
2. The dashboard applies a filter based on the selected value.

All other visualizations that share the same dataset update accordingly.

For a more advanced filtering workflow that lets you navigate to different pages with pre-populated filters, see [Use drill-through to filter data](#drill-through-filter).

### Drill down in pivot tables

In a pivot table with nested row or column fields, viewers can drill down through the hierarchy one level at a time. Drilling down focuses the pivot table on the selected value and cross-filters other visualizations that use the same dataset.

To drill down in a pivot table:

1. Right-click a row or column header value that has a deeper level in its hierarchy.
2. Click **Drill down**.

The pivot table shows only the selected value and its child rows or columns, and all other visualizations that share the same dataset update to reflect the selection.

To reverse a drill, click **Drill up** in the visualization's header. If you drilled down on both a row field and a column field, click **Drill up**, and then select **Rows** or **Columns** to choose which axis to step back up.
