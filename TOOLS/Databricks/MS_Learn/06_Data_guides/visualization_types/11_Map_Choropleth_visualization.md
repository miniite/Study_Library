---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/11_Map_Choropleth_visualization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Map (Choropleth) visualization

[← Line chart](<10_Line_chart.md>) · [Pie charts →](<12_Pie_charts.md>) · section 11/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In choropleth visualizations, geographic localities, such as countries or states, are colored according to the aggregate values of each key column. The query must return geographic locations by name.

Note

Choropleth visualizations do not do any aggregations of data within the result set. All aggregations must be computed within the query itself.

![Map choropleth example](<../../_media/choropleth_d32ba1_b74c6a.png>)

**Configuration values**: For this choropleth visualization, the following values were set:

- Map (dataset column): `Countries`
- Geographic column (dataset column): `Country`
- Geographic type: Short name
- Value column (dataset column): `Revenue`
- Clustering mode: equidistant

**Configuration options**: For choropleth configuration options, see [choropleth configuation options](<../maps/_index.md>).

**SQL query**: For this choropleth visualization, the following SQL query was used to generate the data set.

```sql
SELECT
initcap(n_name) as Country,
sum(c_acctbal)
FROM samples.tpch.customer
join samples.tpch.nation where n_nationkey = c_nationkey
GROUP BY 1
```

## Map (Markers) visualization

In marker visualizations, a marker is placed at a set of coordinates on the map. The query result must return latitude and longitude pairs.

Note

Marker does not do any aggregations of data within the result set. All aggregations must be computed within the query itself.

![Map marker example](<../../_media/marker_eb6e82_c7ca47.png>)

This marker example is generated from a dataset that includes both latitude and longitude values - which are not available in the Databricks sample datasets. For choropleth configuration options, see [marker configuration options](<../maps/_index.md>).
