---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/maps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Map visualizations

**Learn page, split into 5 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about map visualization configuration options for AI/BI dashboards
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/maps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The map visualizations display results on a geographic map. The query result set must include the appropriate geographic data:

- **Choropleth**: Colors geographic localities, such as countries or states, according to the aggregate values of each key column. The query must return geographic locations by name (see [Region lookup tables](#region-lookup-tables) for supported names) or as a [GEOMETRY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type) or [GEOGRAPHY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geography-type) column. For an example, see [Choropleth map](<../types/_index.md>).
- **Point map**: Places a marker at a set of coordinates on the map. The query result must return latitude and longitude pairs or a [GEOMETRY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type) or [GEOGRAPHY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geography-type) column. For an example, see [Point map](<../types/13_Pivot_visualization.md#point-map>).
- **Path map**: Draws lines on the map from a [GEOMETRY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type) or [GEOGRAPHY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geography-type) line column, with one line per row, or by connecting a sequence of points into a line. Use it for routes, transit lines, rivers, borders, or point-by-point trajectories such as GPS tracks. For an example, see [Path map](<../types/12_Line_visualization.md#path-map>).

You can also render shapes from a [GEOMETRY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geometry-type) or [GEOGRAPHY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/data-types/geography-type) column instead of relying on predefined administrative boundaries or separate latitude and longitude columns. See [Custom geographic data](#custom-geographic-data).

## Sections (read in order)

1. [Choropleth options](<01_Choropleth_options.md>)
2. [Region lookup tables](<02_Region_lookup_tables.md>)
3. [Point map options](<03_Point_map_options.md>)
4. [Path map options](<04_Path_map_options.md>)
5. [Custom geographic data](<05_Custom_geographic_data.md>)
