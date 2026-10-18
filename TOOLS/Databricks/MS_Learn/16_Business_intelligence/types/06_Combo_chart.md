---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/06_Combo_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Combo chart

[← Cohort chart](<05_Cohort_chart.md>) · [Counter visualization →](<07_Counter_visualization.md>) · section 6/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Combo charts combine line and bar charts to present the changes over time with proportionality.

![Combo chart example](<../../_media/lakeview_combo_chart_eac7d7_3d1b57.png>)

**Configuration values**: For this combo chart visualization, the following values were set:

- Dataset: samples.tpch.partsupp
- Visualization: Combo
- X-axis: `ps_partkey`
  - Scale Type: `Continuous`
- Y-axis:
  - Bar: `ps_availqty`
  - Aggregation type: `SUM`
  - Line: `ps_supplycost`
  - Aggregation type: `AVG`
- Color by Y-Series:
  - `Sum of ps_availqty`
  - `Average ps_supplycost`

**SQL query**: For this combo chart visualization, the following SQL query was used to generate the dataset.

```sql
SELECT * FROM samples.tpch.partsupp;
```

### Dual-axis combo chart

You can use combo charts to show two different y-axes. With your combo chart widget selected, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu on the **Y axis** settings in the chart configuration panel. Turn on the **Enable dual axis** option.

![Dual-axis combo chart example](<../../_media/lakeview_dual_axis_combo_0a61ed_764d4a.png>)

**Configuration values**: For this combo chart, the **Enable dual axis** option is on. The other configurations are set as follows:

- Dataset: samples.nyctaxi.trips
- Visualization: Combo
- X-axis: `tpep_pickup_datetime`
  - Transform: `Weekly`
  - Scale Type: `Continuous`
- Y-axis:
  - Left Y-axis (Bar): `trip_distance`
    - Transform: `AVG`
  - Right Y-axis (Line): `fare_amount`
    - Transform: `AVG`

Color by Y-series:

- `Average trip_distance`
  - `Average fare_amount`

**SQL query**: The following SQL query was used to generate the dataset:

```sql
SELECT * FROM samples.nyctaxi.trips;
```
