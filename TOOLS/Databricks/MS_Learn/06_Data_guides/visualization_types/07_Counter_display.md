---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/visualization_types/07_Counter_display"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Notebook and SQL editor visualization types - Counter display

[← Combo chart](<06_Combo_chart.md>) · [Heatmap chart →](<08_Heatmap_chart.md>) · section 7/14 of [Notebook and SQL editor visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/14)** - Learn about the types of visualizations available in Databricks notebooks and Databricks SQL, including bar charts, line charts, maps, and more. For AI/BI dashboard visualizations, see dashboard visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types](https://learn.microsoft.com/en-us/azure/databricks/visualizations/visualization-types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Counters display a single value prominently, with an option to compare them against a target value. To use counters, specify which row of data to display on the counter visualization for the **Value Column** and **Target Column**.

Note

Counter only supports aggregation for up to 64,000 rows. If a dataset is larger than 64,000 rows, data will be truncated.

![Counter example](<../../_media/counter_8accd2_5dc3c3.png>)

**Configuration values**: For this counter visualization, the following values were set:

- Value column
  - Dataset column: `avg(o_totalprice)`
  - Row: 1
- Target column:
  - Dataset column: `avg(o_totalprice)`
  - Row: 2
- Format target value: Enable

**SQL query**: For this counter visualization, the following SQL query was used to generate the data set.

```sql
select o_orderdate, avg(o_totalprice)
from samples.tpch.orders
GROUP BY 1
ORDER BY 1 DESC
```

## Funnel visualization

The funnel visualization helps analyze the change in a metric at different stages. To use the funnel, specify a `step` and a `value` column.

Note

Funnel only supports aggregation for up to 64,000 rows. If a dataset is larger than 64,000 rows, data will be truncated.

![Funnel example](<../../_media/funnel_b397ef_ea9efc.png>)

**Configuration values**: For this funnel visualization, the following values were set:

- Step column (dataset column): `o_orderstatus`
- Value column (dataset column): `Revenue`

**SQL query**: For this funnel visualization, the following SQL query was used to generate the data set.

```sql
SELECT o_orderstatus, sum(o_totalprice) as Revenue
FROM samples.tpch.orders
GROUP BY 1
```
