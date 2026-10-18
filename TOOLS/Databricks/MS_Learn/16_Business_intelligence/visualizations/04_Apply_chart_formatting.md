---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/visualizations/04_Apply_chart_formatting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard visualizations - Apply chart formatting

[← Format widget titles and descriptions](<03_Format_widget_titles_and_descripti.md>) · [Format numeric values →](<05_Format_numeric_values.md>) · section 4/7 of [Dashboard visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - On AI/BI dashboards, configure chart types, axes, colors, marker and shape encodings, line patterns, number formats, and rich-text titles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Charts include customizable formatting options for axes, colors, labels, and tooltips. Formatting options vary by chart type and dataset values.

The following screenshot highlights the kebab menus used for formatting the x and y axes.

![A screenshot highlighting the kebab menu to use for formatting the x and y axes.](<../../_media/x_y_axis_kebabs_43754c_2d319e.png>)

### Format axis settings

To format the x-axis or y-axis, use the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the respective **X Axis** or **Y Axis** section of the visualization editing panel.

Configure the following settings:

- **Show axis title:** Enabled by default. Enter a custom title or clear the checkbox to hide the axis title.
- **Show axis values:** Enabled by default. Clear the checkbox to hide axis values.

Depending on the type of data represented, additional controls appear.

For numeric data:

- **Axis range**: Select how the axis range is determined:
  - **Default**: Use an automatic range. On a faceted chart, all subcharts share one range so they're directly comparable.
  - **Per facet**: On a faceted chart, scale the axis to each subchart's own data. This has no effect when the chart isn't faceted. See [Faceting](#faceting).
  - **Custom**: Set fixed **Minimum** and **Maximum** values for the axis.
- **Reverse axis:** Select **Reverse Axis** to show the axis values in descending order.
- **Scale function:** Choose **Linear** or **Log (Symmetric)**.
- Click **Format** to view additional formatting options. **Auto** automatically formats your chart and is selected by default. Click **Custom** to see additional formatting options. See [Format numeric values](#number-formatting).

For categorical data:

- **Label Angle:** Choose the angle at which to apply the labels. **Auto** is selected by default.
- **Sort:** Choose how to order categorical values on the axis:
  - **Alphabetical**: Sort category names alphabetically
  - **By field**: Sort by a measure field value in ascending or descending order. After selecting the sort direction, choose which field to use:
    - **Y axis**: Sort by the measure field displayed on the Y axis
    - **Field**: Sort by any other measure field in the dataset, even if it's not displayed on the chart. Select the field from the dropdown and choose the aggregation (SUM, MIN, MAX, or COUNT). This is useful for ordering categories by metrics that provide context without cluttering the visualization.
  - **Custom**: Arrange values in a specific order. Hover over a value and use the grab-handle to drag it into position.



Note

If any of the listed options are unavailable, they cannot be applied to the selected chart type.
