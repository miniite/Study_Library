---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/11_Histogram_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Histogram chart

[← Heatmap chart](<10_Heatmap_chart.md>) · [Line visualization →](<12_Line_visualization.md>) · section 11/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A histogram plots the frequency that a given value occurs in a dataset. A histogram helps you to understand whether a dataset has values that are clustered around a small number of ranges or are more spread out. A histogram is displayed as a bar chart in which you control the number of distinct bars (also called bins).

![Histogram chart example](<../../_media/histogram_ac759b_54a30f.png>)

**Configuration values**: For this histogram chart visualization, the following values were set:

- Dataset: samples.tpch.orders
- Visualization: Histogram
- X column (dataset column): `o_totalprice`
- Number of bins: 20
- X-axis name (override default value): `Total price`

**Configuration options**: For histogram chart configuration options, see [histogram chart configuration options](<../../06_Data_guides/histogram.md>).

**SQL query**: For this histogram chart visualization, the following SQL query was used to generate the dataset.

```sql
SELECT * FROM samples.tpch.orders;
```
