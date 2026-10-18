---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/14_Scatter_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Scatter chart

[← Pivot table visualization](<13_Pivot_table_visualization.md>) · [overview ↑](<_index.md>) · section 14/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Scatter visualizations are commonly used to show the relationship between two numerical variables. Additionally, a third dimension can be encoded with color to show how the numerical variables are different across groups.

Note

Scatter charts support backend aggregations, providing support for queries returning more than 64K rows of data without truncation of the result set.

![Scatter example](<../../_media/scatter_9853ef_243ef2.png>)

**Configuration values**: For this scatter chart visualization, the following values were set:

- X column (dataset column): `l_quantity`
- Y column (dataset column): `l_extendedprice`
- Group by (dataset column): `l_returnflag`
- X axis name (override default value): `Quantity`
- Y axis name (override default value): `Extended price`

**Configuration options**: For scatter chart configuration options, see [chart configuration options](<../charts.md>).

**SQL query**: For this scatter chart visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.lineitem
```

## Sunburst sequence

A sunburst diagram helps visualize hierarchical data using concentric circles.

Note

Sunburst sequence does not do any aggregations of data within the result set. All aggregations must be computed within the query itself.

![Sunburst example](<../../_media/sunburst_sequence_2522b3_6b3e09.png>)

**SQL query**: For this sunburst visualization, the following SQL query was used to generate the data set.

```sql
SELECT pickup_zip as stage1, dropoff_zip as stage2, sum(fare_amount) as value
FROM samples.nyctaxi.trips
GROUP BY 1, 2
ORDER BY 3 DESC
LIMIT 10
```

## Table

The table visualization displays data in a standard table, but with the ability to manually reorder, hide, and format the data. Table visualizations can display up to 100,000 rows.

Note

Table visualizations do not do any aggregations of data within the result set. All aggregations must be computed within the query itself.

Formatting settings support special data types such as images, JSON, and URLs. For more details, see [table configuration options](<../tables.md>).

## Word cloud

A word cloud visually represents the frequency a word occurs in the data.

Note

Word cloud only supports aggregation for up to 64,000 rows. If a dataset is larger than 64,000 rows, data will be truncated.

![Word cloud example](<../../_media/word_cloud_a41bbd_d75fb2.png>)

**Configuration values**: For this word cloud visualization, the following values were set: test

- Words column (dataset column): `o_comment`
- Words Length Limit: Min = 5
- Frequencies limit: Min = 2

**SQL query**: For this word cloud visualization, the following SQL query was used to generate the data set.

```sql
select * from samples.tpch.orders
```
