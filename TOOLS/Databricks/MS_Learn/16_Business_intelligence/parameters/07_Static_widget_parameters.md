---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/parameters/07_Static_widget_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with dashboard parameters - Static widget parameters

[← Query-based parameters](<06_Query_based_parameters.md>) · [Working with filter widgets and static parameters →](<08_Working_with_filter_widgets_and_st.md>) · section 7/8 of [Work with dashboard parameters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Make dashboards interactive using parameters. Enable viewers to input specific values into dataset queries at runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Static widget parameters are configured directly in a visualization widget, allowing authors to individually parameterize visualization widgets that share the same dataset. This allows for the same dataset to present different views on the canvas.

The example in this section is based on a dataset that queries the `samples.nyctaxi.trips` table. The provided query returns the distance of each trip and categorizes the pickup day as either `Weekday` or `Weekend`. The query parameter filters for results based on whether the pickup occurred on a weekday or weekend.

The query text is provided in the following code block, but the instructions in this section are limited to setting up the associated visualizations configured with static widget parameters. For instructions on setting up a dataset with parameters, see [Add a parameter to a query](#add-parameter-to-query).

```sql
  WITH DayType AS (
    SELECT
      CASE
        WHEN DAYOFWEEK(tpep_pickup_datetime) IN (1, 7) THEN 'Weekend'
        ELSE 'Weekday'
      END AS day_type,
      trip_distance
    FROM samples.nyctaxi.trips
  )
  SELECT day_type, trip_distance
  FROM DayType
  WHERE day_type = :day_type_param
```

To add a static widget parameter to a visualization:

1. Add a visualization widget to the draft dashboard canvas.
2. With the new widget selected, choose the parameterized dataset from the **Dataset** drop-down in the configuration panel.
3. Click **Show filters**. For datasets that include parameters, a **Parameters** section appears in the configuration panel.

   ![A visualization configuration panel showing the option to choose a parameter.](<../../_media/param_visualization_config_c8bbee_f96936.png>)
4. Click the plus sign to the right of the **Parameters** heading and choose a parameter from the drop-down.
5. By default, the parameter value mirrors what is set in the query on the **Data** tab. You can keep it or choose a new value to substitute into the dataset. Navigate away from the text field to show the visualization with the new parameter applied.
6. Review your dashboard.

   The following image shows two visualization widgets. Each is configured as a histogram with a static widget parameter. The chart on the left shows the distribution of trip distances for trips starting on weekdays, while the chart on the right shows the same data for weekends. Both visualizations are based on the same dataset.

   ![Two histograms, configured to use static widget-level parameters, as described.](<../../_media/static_params_histos_b677d2_1263e1.png>)

### Compare data using a filter condition

You can add a filter condition that allows you to compare aggregations on a part of the data to the aggregations applied to the whole dataset.

The following example extends the previous query to include a filter condition where the specified parameter value is `All`, which does not appear in the data. The first part of the filter condition works the same as in the previous example, filtering for results where the `day_type` is either `Weekday` or `Weekend`. The second part of the filter condition checks if the parameter itself is set to a certain value, in this case `All`, that does not appear in the data. When you set the default value for that parameter in the dataset editor, you're effectively bypassing the filter when neither `Weekday` nor `Weekend` are passed in as values.

```sql
WITH DayType AS (
  SELECT
    CASE
      WHEN DAYOFWEEK(tpep_pickup_datetime) IN (1, 7) THEN 'Weekend'
      ELSE 'Weekday'
    END AS day_type,
    trip_distance
  FROM
    samples.nyctaxi.trips
)
SELECT
  day_type,
  trip_distance
FROM
  DayType
WHERE
  day_type = :day_type_param
  OR :day_type_param = 'All'
```

Note

This example uses a custom string value (`'All'`) for single-value parameters where "All" is defined as a static option. For multi-select parameters, use `OR :parameter IS NULL` instead to handle "All" selections. See [Allow multiple selections](#multi-select).

You can use this dataset to configure three visualization widgets, with the `day_type_param` set to `All`, `Weekday` and `Weekend` respectively. Then, dashboard viewers can compare each dataset filtered by day type to the whole dataset.

The following GIF shows how you can quickly build three charts from the dataset created with this query.

1. The first chart is configured to show the **Trip Distances by Day Type** dataset with a parameter value set to **Weekday**.
2. Clone the chart to maintain all the applied configurations.
3. To show data for trips taken on the weekend, adjust the static parameter to **Weekend**.
4. Clone the new chart to maintain all of the previously applied configurations.
5. Set the parameter in the new chart to **All** to show total trip counts by distance for weekend and weekday trips.



## Use parameters in text widgets

You can reference dashboard parameters in text widgets using the `@` sign followed by the parameter keyword. This works in the widget content, title, and description. When a viewer selects a parameter value, the text widget updates to reflect the current selection.

For example, if your dashboard has a parameter with the keyword `region`, you can write `Sales data for @region` in a text widget title or body and it renders with the selected value.

You can also reference filters in a visualization widget's title and description. See [Reference a filter or a field](<../visualizations/_index.md>).

## Show parameters on the dashboard

Adding a filter to your dashboard canvas allows viewers to select and modify parameter values to interactively explore and analyze the data. If you do not expose the parameter on the dashboard, viewers only see query results that use the default parameter value that you set in the query.

To add a parameter to your dashboard:

1. Click ![Filter Icon](<../../_media/lakeview_filter_ed1806_3355e8.png>) **Add a filter (field/parameter)**.
2. Click ![add field icon](<../../_media/lakeview_add_vis_field_6a0ef7_97a5a3.png>) next to **Parameters** in the configuration panel.
3. Click the parameter name you want the viewer to use with this widget.
