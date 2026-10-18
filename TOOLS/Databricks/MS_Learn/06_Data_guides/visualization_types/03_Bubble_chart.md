---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/03_Bubble_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Bubble chart

[← Bar chart](<02_Bar_chart.md>) · [Box chart →](<04_Box_chart.md>) · section 3/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Bubble charts are scatter charts where the size of each point marker reflects a relevant metric.

Note

Bubble charts support backend aggregations, providing support for queries returning more than 64K rows of data without truncation of the result set.

![Bubble example](<../../_media/bubble_9985b0_4f0773.png>)

**Configuration values**: For this bubble chart visualization, the following values were set:

- X (dataset column): `l_quantity`
- Y columns (dataset column): `l_extendedprice`
- Group by (dataset column): `l_returnflag`
- Bubble size column (dataset column): `l_tax`
- Bubble size coefficient: 20
- Bubble size proportional to: `Area`
- X axis name (override default value): `Quantity`
- Y axis name (override default value): `Extended price`

**Configuration options**: For bubble chart configuration options, see [chart configuration options](<../charts.md>).

**SQL query**: For this bubble chart visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.lineitem where l_quantity < 45
```
