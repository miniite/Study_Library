---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/filters/08_Use_drill_through_to_filter_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use dashboard filters - Use drill-through to filter data

[← Ignore filters for a widget](<07_Ignore_filters_for_a_widget.md>) · [overview ↑](<_index.md>) · section 8/8 of [Use dashboard filters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to use filter widgets on dashboards to focus on selected dataset fields and parameters.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Drill-through lets you structure a report so that viewers can click a specific segment of data to open a target page filtered by their selection. When the target page opens, any visualization based on the same dataset as the source selection is automatically filtered. If the target page includes filters based on the same dataset, those filters are automatically populated with the selected segment from the source visualization.



The following visualization types support drill-through:

- Area
- Bar
- Box chart
- Combo
- Heatmap
- Histogram
- Line
- Pie
- Pivot table
- Scatter
- Point map
- Table

### Supported drill-through selection types and filter types

The source chart must include a data type that matches the data type in the applied filter. For example, numeric data must have a numeric filter.

The following table outlines compatible selection types and filter types:

| Source data selection type | Target filter types |
| --- | --- |
| Single selection across multiple categorical dimensions | - Single-value drop-down - Multi-value drop-down |
| Single-selection across multiple quantitative dimensions | - Single-value drop-down - Multi-value drop-down |
| Multi-selection within one categorical dimension | Multi-value drop-down |
| Multi-selection within one quantitative dimension | Multi-value drop-down |
| Single-selection within one date-binned temporal value | Date range filter |

Note

When enabling drill-through on date fields, use a date transformation (such as **DAILY**) to ensure values are recognized as dates. Drill-through might not work as expected when date fields are shown using a categorical scale and no transformation, particularly when the underlying field is datetime rather than date, because drill-through requires exact-value matching.

The following drill-through cases are not yet supported:

- Multi-selection with multiple categorical dimensions.
- Multi-selection with multiple quantitative dimensions.
- Multi-selection with multiple date-binned temporal values.

### Use drill-through

To set up drill-through as a dashboard author:

1. Use the following snippet to create a dataset for the example visualizations. Name the dataset **all trips**.

   ```sql
   SELECT
     DATE(tpep_pickup_datetime) AS trip_date,
     HOUR(tpep_pickup_datetime) AS pickup_hour,
     COUNT(*) AS trip_count,
     ROUND(AVG(trip_distance), 2) AS avg_distance,
     ROUND(AVG(fare_amount), 2) AS avg_fare
   FROM samples.nyctaxi.trips
   GROUP BY trip_date, pickup_hour
   ORDER BY trip_date;
   ```
2. On the canvas, name the default page, **Overview**.
3. Create a visualization with the following configuration.

   - Dataset: **all trips**
   - Visualization: **Bar**
   - X axis: **DAILY(trip\_date)**
   - Y axis: **SUM(avg\_fare)**
4. Create a new page and name it **Details**.
5. Create a visualization with the following configuration:

   - Dataset: **all trips**
   - Visualization: **Table**
   - Columns: Select **Show/hide all**

To drill through to target pages as a dashboard viewer:

1. Right-click a segment of data in the source chart.
2. Click **Drill to** and then the page name that you want to visit.
