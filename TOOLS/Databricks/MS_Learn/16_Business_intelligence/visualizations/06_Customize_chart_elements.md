---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/visualizations/06_Customize_chart_elements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard visualizations - Customize chart elements

[← Format numeric values](<05_Format_numeric_values.md>) · [Generate a forecast →](<07_Generate_a_forecast.md>) · section 6/7 of [Dashboard visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - On AI/BI dashboards, configure chart types, axes, colors, marker and shape encodings, line patterns, number formats, and rich-text titles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can format chart legends, colors, marker shapes, line patterns, tooltips, and value labels.

### Chart colors

To change chart colors:

1. Click a color in the chart to open the color picker.
2. Enter a HEX or RGB value for an exact color.
3. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the **Color** section to adjust the opacity of all colors.

### Consistent colors across widgets

When a chart colors by a categorical field, dashboards automatically use the same color for the same value across every widget on the dashboard. For example, if one chart shows `Australia` in one color, every other chart on the dashboard that colors by the same field shows `Australia` in that color.

Widgets share colors only when they color by the same field from the same dataset. A field with the same name from a different dataset keeps its own colors. Color consistency is scoped to a single dashboard, so colors don't carry across dashboards. This applies to **Color by field** and does not apply to **Color by series**.

To use a specific color for a value, set it in the color picker. A color you set manually takes precedence over the automatic assignment.

To set the automatic color for a value across the whole dashboard (rather than on one widget at a time), use color mappings in the dashboard's theme settings. See [Create or update the workspace theme](<../themes.md#create-update>).

![The Color mappings section of the Color palette tab, showing value names mapped to color swatches.](<../../_media/color_mapping_962cf9_a06042.png>)

### Legend

Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu in the **Color** section to show options for changing the visibility, title, or position of the chart legend. The following options are available:

- **Show legend:** Use the checkbox to show or hide the legend.
- **Show legend title:** Use the checkbox to show or hide the legend title. When the title is visible, you can type to override the default value, which is the column name.
- **Legend position:** Use the drop-down to adjust the legend's placement in the visualization widget. Legends can be positioned at the top, bottom, left, or right of the visualization.

### Tooltips

Tooltips display precise measures of the data under the pointer. By default, they show values from the x-axis, y-axis, and any color/grouping fields. To add more fields to a tooltip:

1. Click the ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon in the **Tooltip** section of the visualization editor.
2. Use the drop-down to select additional fields, or use the text entry box to search by name.

Note

If the **Tooltip** section is not present in the visualization editor, that chart type does not support tooltip customization.

### Value labels

Use the toggle to turn data labels on or off. When enabled, you can choose how the labels display:

- **Auto**: Displays y-axis values as labels.
- **Field**: Select a specific field to display as labels. You can apply a transformation (such as SUM or AVG) and choose formatting options for the selected field.

On waterfall charts, the **Min** and **Max** display options place labels on the bars with the lowest and highest running total. If you show the total bar, it gets a value label whenever labels are on.

Null values are not displayed as labels on the chart. You can use conditional logic to selectively display labels.

The following query creates a dataset where labels appear only for specific data points:

```sql
SELECT
  *,
  CASE
    WHEN pickup_zip = 10009 THEN fare_amount
    ELSE NULL
  END AS custom_label
FROM
  samples.nyctaxi.trips
```

When you use `custom_label` as the value label field, only data points where `pickup_zip = 10009` display labels showing the `fare_amount`. All other data points with null values appear on the chart without labels.

![A visualization showing only one line with value labels.](<../../_media/null_value_labels_107cd1_5249ff.png>)

### Size settings

The **Size** setting controls visual dimensions for line charts, scatter charts, bubble charts, and point maps. Its usage depends on the chart type:

**Line charts:**

- If no series are specified in the **Size** area, the slider changes all line thickness uniformly.
- If series are specified in the **Size** area, you can set different thickness values for each series.

**Scatter and bubble charts:**

- Add a field to the **Size** setting to vary the point marker size based on a metric.
- When size is based on a data field, the chart becomes a bubble chart where each point's size reflects the metric value.

**Point maps:** Use the **Size** setting to vary map marker sizes based on a quantitative field, showing magnitude at different geographical locations.

### Marker

On line charts, the **Marker** setting draws a marker at each data point along a line. Click the marker swatch to set one shape for every point, or click the ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon in the **Marker** section to vary the marker shape by a categorical field, such as a different shape for each series. Available shapes include a circle, square, diamond, cross, X, star, and triangles.

The **Marker** setting applies to line charts only. On scatter charts, use the **Shape** setting instead.

### Shape

On scatter charts, the **Shape** setting controls the shape of each point. Click the shape swatch to set one shape for every point, or click the ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon in the **Shape** section to vary the shape by a categorical field, such as a different shape for each category. Available shapes include a circle, square, diamond, cross, X, star, and triangles.

The **Shape** setting applies to scatter charts only. On line charts, use the **Marker** setting instead.

### Pattern

On line and combo charts, the **Pattern** setting controls the dash style of each line. Click the ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon in the **Pattern** section to choose a categorical field that varies the dash style of each line, such as a solid line for one series and a dashed line for another. The available styles are solid, dashed, and dotted.

The **Marker** and **Shape** settings aren't available on combo charts or charts that plot multiple measures. On those charts, use the **Pattern** setting to distinguish line series.

### Gridlines

Charts support toggling gridlines on and off to improve readability. Gridlines appear by default on supported chart types and help viewers interpret data points by providing visual reference lines aligned with axis values.

To toggle gridlines:

1. In the visualization configuration panel, locate the gridline options.
2. Use the toggle to show or hide gridlines for the chart.

Gridlines automatically adjust based on your custom background colors and axis formatting settings.

### Annotations

Annotations are horizontal or vertical reference lines that you can add to charts to track thresholds, targets, or benchmarks. Annotation lines can be a fixed constant value or driven by your data, such as an average or a specific measure.

![Chart with annotation lines.](<../../_media/annotation_lines_742ec3_5b9253.png>)

The following chart types support annotations:

- **Constant and Custom**: Area, Bar, Box, Combo, Heatmap, Histogram, Line, Scatter, and Waterfall
- **Aggregate**: Area, Bar, Box, Line, and Scatter only. Not available on charts with 100% stack layout.

To add an annotation:

1. In the visualization configuration panel, locate the **Annotation** section.
2. Click the ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon to add a new annotation.
3. Select the line orientation:
   - **Horizontal**: Draws a line parallel to the x-axis at a specified y-axis value.
   - **Vertical**: Draws a line parallel to the y-axis at a specified x-axis value.
4. Select the annotation type and configure it:
   - **Constant**: Enter a fixed value where the line should appear.
   - **Aggregate Y** (horizontal) / **Aggregate X** (vertical): Select an aggregation (**Avg**, **Min**, or **Max**). The line position is calculated as an aggregation over the underlying chart data.
   - **Custom**: Select a field or measure from your dataset. The line position is calculated in a separate query. If you select an aggregated field, a single line is drawn. If you select a non-aggregated field, one line is drawn per returned row.
5. (Optional) Enter a label. The label appears on the chart next to the line.
6. (Optional) Click the color picker to customize the line color.

You can add multiple annotations to a single chart to track different thresholds or reference points.
