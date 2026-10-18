---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/04_Box_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Box chart

[← Bubble chart](<03_Bubble_chart.md>) · [Cohort analysis →](<05_Cohort_analysis.md>) · section 4/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The box chart visualization shows the distribution summary of numerical data, optionally grouped by category. Using a box chart visualization, you can quickly compare the value ranges across categories and visualize the locality, spread and skewness groups of the values through their quartiles. In each box, the darker line shows the interquartile range. For more information about interpreting box plot visualizations, see the [Box chart article](https://en.wikipedia.org/wiki/Box_plot) on Wikipedia.

Note

Box charts only support aggregation for up to 64,000 rows. If a dataset is larger than 64,000 rows, data will be truncated.

![Box chart example](<../../_media/box_3392cf_6ba32c.png>)

**Configuration values**: For this box chart visualization, the following values were set:

- X column (dataset column): `l_returnflag`
- Y columns (dataset column): `l_extendedprice`
- Group by (dataset column): `l_shipmode`
- X axis name (override default value): `Return flag`
- Y axis name (override default value): `Extended price`

**Configuration options**: For box chart configuration options, see [box chart configuation options](<../boxplot.md>).

**SQL query**: For this box chart visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.lineitem
```
