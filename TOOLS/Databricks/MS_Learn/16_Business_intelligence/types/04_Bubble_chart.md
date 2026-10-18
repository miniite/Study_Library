---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/types/04_Bubble_chart"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# AI/BI dashboard visualization types - Bubble chart

[← Box chart](<03_Box_chart.md>) · [Cohort chart →](<05_Cohort_chart.md>) · section 4/17 of [AI/BI dashboard visualization types](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/17)** - Learn about the types of visualizations available in AI/BI dashboards, including area, bar, line, maps, sankey, and more. For notebook and SQL visualizations, see notebook visualization types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/visualizations/types); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Bubble charts are scatter charts where the size of each point marker reflects a relevant metric. To make a bubble chart, select **Scatter** as your visualization type. In the **Size** setting, select the metric you want represented by the size of the markers.

![Bubble chart visualization example](<../../_media/bubble_scatter_419318_b5bedc.png>)

**Configuration values**: For the provided bubble chart example, the following values were set:

- Dataset: NYC taxi trips
- Visualization: Scatter
- Title: `Trip distance, fares, and trip duration`
- X-axis:
  - Field: `trip_distance`
  - Scale type: `Continuous`
  - Transform: `None`
- Y-axis:
  - Field: `fare_amount`
  - Scale type: `Continuous`
  - Transform: `None`
- Color by:
  - Field: `pickup_zip`
- Size:
  - Field: `minutes_in_taxi`
  - Transform: `None`

**SQL query**: For this bubble chart visualization, the following SQL query was used to generate the dataset.

```sql
SELECT
  *,
  TIMESTAMPDIFF(MINUTE, tpep_pickup_datetime, tpep_dropoff_datetime) AS minutes_in_taxi
FROM samples.nyctaxi.trips
LIMIT 500;
```

## Choropleth map

In choropleth visualizations, geographic localities, such as countries or states, are colored according to the aggregate values of each key column. The query must return geographic locations by name. Users can create maps that display administrative boundaries at the country, state or province, and county or district level.

![Choropleth map example](<../../_media/choropleth_example_d9998d_f95281.png>)

For a configuration example and choropleth map options, see [Choropleth options](<../maps/_index.md>).
