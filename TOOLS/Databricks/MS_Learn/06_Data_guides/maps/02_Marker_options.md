---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/maps/02_Marker_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/maps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Map options - Marker options

[← Choropleth options](<01_Choropleth_options.md>) · [Supported map values →](<03_Supported_map_values.md>) · section 2/3 of [Map options](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about map visualization configuration options in Azure Databricks notebooks and Databricks SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/maps](https://learn.microsoft.com/en-us/azure/databricks/visualizations/maps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section covers marker visualization options.

### General

- **Latitude column**: Latitude portion of the coordinate pair.
- **Longitude column**: Longitude portion of the coordinate pair.
- **Group by** The column to use for grouping, if different from the original query.

### Format

- **Show tooltip**: If selected, a tooltip displays when you hover the mouse over a marker in the visualization.
- **Tooltip template**: Override the default tooltip template using a format you specify.
- **Show popup**: If selected, a popup displays when you click a marker in the visualization.
- **Popup template**: Override the default popup template using a format you specify.

### Style

- **Map tiles**: Override the default map tiles with one of the included sets.
- **Cluster markers**: If selected, markers that are close to each other are clustered into a single marker that indicates the number of markers in the cluster.
- **Override default style**: If selected, you can override the marker shape, icon, color, background color, and border color.

To hide a series in a visualization, click the series in the legend. To show the series again, click it again in the legend.

To show only a single series, double-click the series in the legend. To show other series, click each one.
