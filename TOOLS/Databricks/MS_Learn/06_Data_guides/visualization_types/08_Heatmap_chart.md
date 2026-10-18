---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/08_Heatmap_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Heatmap chart

[← Counter display](<07_Counter_display.md>) · [Histogram charts →](<09_Histogram_charts.md>) · section 8/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Heatmap charts blend features of bar charts, stacking, and bubble charts allowing you to visualize numerical data using colors. A common color palette for a heatmap shows the highest values using warmer colors, like orange or red, and the lowest values using cooler colors, like blue or purple.

For example, consider the following heatmap that visualizes the most frequently occurring distances of taxi rides on each day and groups the results by the day of the week, distance, and the total fare.

Note

Heatmap charts support backend aggregations, providing support for queries returning more than 64K rows of data without truncation of the result set.

![Heatmap example](<../../_media/heatmap_a3ef96_cfad5b.png>)

**Configuration values**: For this heatmap chart visualization, the following values were set:

- X column (dataset column): `o_orderpriority`
- Y columns (dataset column): `o_orderstatus`
- Color column:
  - Dataset column: `o_totalprice`
  - Aggregation type: `Average`
- X axis name (override default value): `Order priority`
- Y axis name(override default value): `Order status`
- Color name (override default value): `Average price`
- Color scheme (override default value): `YIGnBu`

**Configuration options**: For heatmap configuration options, see [heatmap chart configuation options](<../heatmap.md>).

**SQL query**: For this heatmap chart visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.orders
```
