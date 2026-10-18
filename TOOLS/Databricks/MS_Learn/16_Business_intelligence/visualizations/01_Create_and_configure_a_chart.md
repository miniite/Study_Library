---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/visualizations/01_Create_and_configure_a_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboard visualizations - Create and configure a chart

[← overview](<_index.md>) · [View the visualization query →](<02_View_the_visualization_query.md>) · section 1/7 of [Dashboard visualizations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - On AI/BI dashboards, configure chart types, axes, colors, marker and shape encodings, line patterns, number formats, and rich-text titles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After adding a visualization widget to the canvas, the **Visualization Configuration** panel appears on the right side of the screen. By default, the first dataset listed on the **Data** tab is selected, and the default visualization type is a **Bar** chart.

![A blank visualization widget and the visualization configuration panel.](<../../_media/visualization_config_6acce9_5b7989.png>)

To create a chart, use the following steps:

1. **Select a dataset:** Use the **Dataset** drop-down to choose the dataset for your visualization.
2. **Add filters (optional):** Click **Show filters** to apply a static filter or parameter to your visualization. You can filter on any field. If your dataset includes a parameter, an option to apply it will also appear.
3. **Choose a visualization type:** Select a visualization type from the **Visualization** drop-down menu. For details about available visualization types and their configurations, see [AI/BI dashboard visualization types](<../types/_index.md>).
4. **Define x-axis and y-axis fields:** After selecting a dataset, choose the fields to display on the x-axis and y-axis. You can reorder fields by dragging them into the desired position. For chart labels, you can use the display name field to rename the axis label.

Note

If you use the Genie Code to generate a chart, the dataset and visualization selections automatically adjust based on your request. For step-by-step guidance on creating AI-assisted visualizations, see [Use Genie Code for dashboard authoring](<../../11_Genie/dashboard_agent.md>).
