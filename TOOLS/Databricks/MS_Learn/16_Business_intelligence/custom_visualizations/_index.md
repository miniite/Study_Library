---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_visualizations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom visualizations in AI/BI dashboards

**Learn page, split into 10 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations)

<!-- explainer:start -->
> **From Microsoft Learn** - Use custom visualizations to build Vega-Lite charts in AI/BI dashboards, including gauge, radar, bullet, sunburst, and radial charts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/custom-visualizations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Custom visualizations let you customize charts in AI/BI dashboards beyond the built-in visualization types. Custom visualizations use the [Vega-Lite](https://vega.github.io/vega-lite/) library to render charts from a JSON specification.

Custom visualizations can render specialized chart types that go beyond the built-in options. The following phylogenetic tree uses a force-directed layout to group related records around shared group and family centers:

![Phylogenetic tree chart example](<../../_media/phylo_tree_f93e1c_817994.png>)

To build a chart step by step, see [Example visualizations](#example-charts). To reference the specifications for other chart types, see [More chart specifications](#examples).

## Sections (read in order)

1. [Create a custom visualization](<01_Create_a_custom_visualization.md>)
2. [Inherit the dashboard theme](<02_Inherit_the_dashboard_theme.md>)
3. [Filter other widgets on selection](<03_Filter_other_widgets_on_selection.md>)
4. [Example visualizations](<04_Example_visualizations.md>)
5. [More chart specifications - Bullet chart](<05_More_chart_specifications_Bullet_c.md>)
6. [More chart specifications - Gauge](<06_More_chart_specifications_Gauge.md>)
7. [More chart specifications - Radar chart](<07_More_chart_specifications_Radar_ch.md>)
8. [More chart specifications - Radial chart](<08_More_chart_specifications_Radial_c.md>)
9. [More chart specifications - Sunburst chart](<09_More_chart_specifications_Sunburst.md>)
10. [Limitations](<10_Limitations.md>)
