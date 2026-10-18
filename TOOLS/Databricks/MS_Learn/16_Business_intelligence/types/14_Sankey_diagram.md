---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/14_Sankey_diagram"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Sankey diagram

[← Pivot visualization](<13_Pivot_visualization.md>) · [Scatter visualization →](<15_Scatter_visualization.md>) · section 14/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A sankey diagram visualizes the flow from one set of values to another.

![Sankey example](<../../_media/sankey_d1555e_2129ea.png>)

**Configuration values**: For this sankey diagram, the following values were set:

- Dataset: samples.nyctaxi.trips
- Visualization: Sankey
- Stages
  - `stage1`
  - `stage2`
  - `stage3`
- Value
  - SUM(value)

**SQL query**: For this Sankey visualization, the following SQL query was used to generate the dataset.

```sql
SELECT
  CASE
    WHEN pickup_zip BETWEEN 10000 AND 10299 THEN 'Manhattan'
    WHEN pickup_zip BETWEEN 11200 AND 11299 THEN 'Brooklyn'
    WHEN pickup_zip BETWEEN 11300 AND 11499 THEN 'Queens'
    ELSE 'Other'
  END AS stage1,

  CASE
    WHEN dropoff_zip BETWEEN 10000 AND 10299 THEN 'Manhattan'
    WHEN dropoff_zip BETWEEN 11200 AND 11299 THEN 'Brooklyn'
    WHEN dropoff_zip BETWEEN 11300 AND 11499 THEN 'Queens'
    ELSE 'Other'
  END AS stage2,

  CASE
    WHEN fare_amount < 8 THEN 'Low'
    WHEN fare_amount <= 15 THEN 'Medium'
    ELSE 'High'
  END AS stage3,

  SUM(fare_amount) AS value
FROM samples.nyctaxi.trips
GROUP BY 1, 2, 3
ORDER BY value DESC
LIMIT 50;
```
