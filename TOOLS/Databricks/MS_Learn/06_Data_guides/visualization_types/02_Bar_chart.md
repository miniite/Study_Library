---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/02_Bar_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Bar chart

[← Area chart](<01_Area_chart.md>) · [Bubble chart →](<03_Bubble_chart.md>) · section 2/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Bar charts represent the change in metrics over time or to show proportionality, similar to a [pie](#pie) chart.

Note

Bar charts support backend aggregations, providing support for queries returning more than 64K rows of data without truncation of the result set.

![Bar chart example](<../../_media/stacked_bar_chart_c25088_57cb2e.png>)

**Configuration values**: For this bar chart visualization, the following values were set:

- X column:
  - Dataset column: `o_orderdate`
  - Date level: `Months`
- Y columns:
  - Dataset column: `o_totalprice`
  - Aggregation type: `Sum`
- Group by (dataset column): `o_orderpriority`
- Stacking: `Stack`
- X axis name (override default value): `Order month`
- Y axis name (override default value): `Total price`

**Configuration options**: For bar chart configuration options, see [chart configuration options](<../charts.md>).

**SQL query**: For this bar chart visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.orders
```
