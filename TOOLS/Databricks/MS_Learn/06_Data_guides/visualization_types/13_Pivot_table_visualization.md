---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/13_Pivot_table_visualization"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Pivot table visualization

[← Pie charts](<12_Pie_charts.md>) · [Scatter chart →](<14_Scatter_chart.md>) · section 13/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A pivot table visualization aggregates records from a query result into a new tabular display. It's similar to `PIVOT` or `GROUP BY` statements in SQL. You configure the pivot table visualization with drag-and-drop fields.

Note

Pivot tables support backend aggregations, providing support for queries returning more than 64K rows of data without truncation of the result set. However, Pivot table (legacy) only support aggregation for up to 64,000 rows. If a dataset is larger than 64,000 rows, data will be truncated.

![Pivot table example](<../../_media/pivot_table_41ad18_00109d.png>)

**Configuration values**: For this pivot table visualization, the following values were set:

- Select rows (dataset column): `l_returnflag`
- Select columns (dataset column): `l_shipmode`
- Cell
  - Dataset column: `l_quantity`
  - Aggregation type: Sum
  - Color cells by value: On

**SQL query**: For this pivot table visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.lineitem
```

## Sankey

A sankey diagram visualizes the flow from one set of values to another.

Note

Sankey visualizations do not do any aggregations of data within the result set. All aggregations must be computed within the query itself.

![Sankey example](<../../_media/sankey_63ffed_453905.png>)

**SQL query**: For this Sankey visualization, the following SQL query was used to generate the data set.

```sql
SELECT pickup_zip as stage1, dropoff_zip as stage2, sum(fare_amount) as value
FROM samples.nyctaxi.trips
GROUP BY 1, 2
ORDER BY 3 DESC
LIMIT 10
```
