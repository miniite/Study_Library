---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/06_Combo_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Combo chart

[← Cohort analysis](<05_Cohort_analysis.md>) · [Counter display →](<07_Counter_display.md>) · section 6/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Combo charts combine [line](#line) and [bar](#bar) charts to present the changes over time with proportionality.

Note

Combo charts support backend aggregations, providing support for queries returning more than 64K rows of data without truncation of the result set.

![Combo example](<../../_media/combo_5ba73b_3f68ea.png>)

**Configuration values**: For this combo chart visualization, the following values were set:

- X column:
  - Dataset column: `l_shipdate`
  - Date level: `Months`
- Y columns:
  - First dataset column: `l_extendedprice`
  - Aggregation type: average
  - Second dataset column: `l_quantity`
  - Aggregation type: average
- X axis name (override default value): `Ship date`
- Left Y axis name (override default value): `Quantity`
- Right Y axis name (override default value): `Average price`
- Series:
  - Order1 (dataset column): `AVG(l_extendedprice)`
  - Y axis: right
  - Type: Line
  - Order2 (dataset column): `AVG(l_quantity)`
  - Y axis: left
  - Type: Bar

**Configuration options**: For combo chart configuration options, see [chart configuration options](<../charts.md>).

**SQL query**: For this combo chart visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.lineitem
```
