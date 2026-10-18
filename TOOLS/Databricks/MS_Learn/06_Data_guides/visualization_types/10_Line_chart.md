---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/10_Line_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Line chart

[← Histogram charts](<09_Histogram_charts.md>) · [Map (Choropleth) visualization →](<11_Map_Choropleth_visualization.md>) · section 10/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Line charts present the change in one or more metrics over time.

Note

Line charts support backend aggregations, providing support for queries returning more than 64K rows of data without truncation of the result set.

![Line chart example](<../../_media/line_chart_58417e_dfeedb.png>)

**Configuration values**: For this line chart visualization, the following values were set:

- X column:
  - Dataset column: `o_orderdate`
  - Date level: `Years`
- Y columns:
  - Dataset column: `o_totalprice`
  - Aggregation type: `Average`
- Group by (dataset column): `o_orderpriority`
- X axis name (override default value): `Order year`
- Y axis name (override default value): `Average price`

**Configuration options**: For line chart configuration options, see [chart configuration options](<../charts.md>).

**SQL query**: For this line chart visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.orders
```
