---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_visualizations/01_Create_a_custom_visualization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom visualizations in AI/BI dashboards - Create a custom visualization

[← overview](<_index.md>) · [Inherit the dashboard theme →](<02_Inherit_the_dashboard_theme.md>) · section 1/10 of [Custom visualizations in AI/BI dashboards](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Use custom visualizations to build Vega-Lite charts in AI/BI dashboards, including gauge, radar, bullet, sunburst, and radial charts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a custom visualization:

1. Select a dataset.
2. In the visualization configuration pane, select **Custom Viz** under the **Advanced** visualization section.
3. In the **Fields** section, add the fields you want to use. Each field has a unique **Name**. Reference fields in your Vega-Lite specification using these names.
4. Enter your Vega-Lite JSON specification in the **Vega-Lite specification** editor.

## Reference dataset columns

Reference columns in a Vega-Lite specification in one of the following ways:

- Use `"field": "{columnName}"`. The following example assigns the `xField` column to the x-axis:

  ```json
  "encoding": {
    "x": { "field": "xField", "type": "quantitative" }
  }
  ```
- In expressions, use `datum["{columnName}"]` or `datum.{columnName}`. The following example defines a new `x` column from the `r` and `angle` columns:

  ```json
  { "calculate": "datum.r * cos(datum.angle)", "as": "x" }
  ```

For more information, see [`datum`](https://vega.github.io/vega/docs/expressions/#datum) in the Vega expressions documentation.
