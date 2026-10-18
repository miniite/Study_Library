---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/09_Histogram_charts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Histogram charts

[← Heatmap chart](<08_Heatmap_chart.md>) · [Line chart →](<10_Line_chart.md>) · section 9/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A histogram plots the frequency that a given value occurs in a dataset. A histogram helps you to understand whether a dataset has values that are clustered around a small number of ranges or are more spread out. A histogram is displayed as a bar chart in which you control the number of distinct bars (also called bins).

Note

Histogram charts support backend aggregations, providing support for queries returning more than 64K rows of data without truncation of the result set.

![Histogram chart example](<../../_media/histogram_ac759b_54a30f.png>)

**Configuration values**: For this histogram chart visualization, the following values were set:

- X column (dataset column): `o_totalprice`
- Number of bins: 20
- X axis name (override default value): `Total price`

**Configuration options**: For histogram chart configuration options, see [histogram chart configuration options](<../histogram.md>).

**SQL query**: For this histogram chart visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.orders
```
