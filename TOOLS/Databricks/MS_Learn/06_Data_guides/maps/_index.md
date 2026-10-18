---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/maps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/maps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Map options

**Learn page, split into 3 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/visualizations/maps)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about map visualization configuration options in Azure Databricks notebooks and Databricks SQL.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/maps](https://learn.microsoft.com/en-us/azure/databricks/visualizations/maps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The map visualizations display results on a geographic map. The query result set must include the appropriate geographic data:

- **Choropleth**: Geographic localities, such as countries or states, are colored according to the aggregate values of each key column. The query must return geographic locations by name. For an example, see [choropleth example](<../visualization_types/_index.md>).
- **Marker**: A marker is placed at a set of coordinates on the map. The query result must return latitude and longitude pairs. For an example, see [marker example](<../visualization_types/_index.md>).

This page describes the configuration options available when creating visualizations in the SQL editor or a notebook. To learn how to work with visualizations in AI/BI dashboards, see [Dashboard visualizations](<../../16_Business_intelligence/visualizations/_index.md>).

## Sections (read in order)

1. [Choropleth options](<01_Choropleth_options.md>)
2. [Marker options](<02_Marker_options.md>)
3. [Supported map values](<03_Supported_map_values.md>)
