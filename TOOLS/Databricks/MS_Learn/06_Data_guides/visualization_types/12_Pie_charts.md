---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/12_Pie_charts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Pie charts

[← Map (Choropleth) visualization](<11_Map_Choropleth_visualization.md>) · [Pivot table visualization →](<13_Pivot_table_visualization.md>) · section 12/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pie charts show proportionality between metrics. They are *not* meant for conveying time series data.

Note

Pie charts support backend aggregations, providing support for queries returning more than 64K rows of data without truncation of the result set.

![Pie chart example](<../../_media/pie_chart_58057d_4096c3.png>)

**Configuration values**: For this pie chart visualization, the following values were set:

- X column (dataset column): `o_orderpriority`
- Y columns:
  - Dataset column: `o_totalprice`
  - Aggregation type: `Sum`
- Label (override default value): `Total price`

**Configuration options**: For pie chart configuration options, see [chart configuration options](<../charts.md>).

**SQL query**: For this pie chart visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.orders
```
