---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/01_Area_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Area chart

[← overview](<_index.md>) · [Bar chart →](<02_Bar_chart.md>) · section 1/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Area charts combine the line and bar chart to show how one or more groups' numeric values change over the progression of a second variable, typically that of time. They are often used to show sales funnel changes through time.

Note

Area charts support backend aggregations, providing support for queries returning more than 64K rows of data without truncation of the result set.

![Area chart example](<../../_media/stacked_area_chart_cc8b43_7b41bb.png>)

**Configuration values**: For this area chart visualization, the following values were set:

- X column:
  - Dataset column: `o_orderdate`
  - Date level: `Years`
- Y columns:
  - Dataset column: `o_totalprice`
  - Aggregation type: `Sum`
- Group by (dataset column): `o_orderpriority`
- Stacking: `Stack`
- X axis name (override default value): `Order year`
- Y axis name (override default value): `Total price`

**Configuration options**: For area chart configuration options, see [chart configuration options](<../charts.md>).

**SQL query**: For this area chart visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.orders
```
