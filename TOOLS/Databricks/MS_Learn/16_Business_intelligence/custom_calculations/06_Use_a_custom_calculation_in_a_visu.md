---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_calculations/06_Use_a_custom_calculation_in_a_visu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are custom calculations? - Use a custom calculation in a visualization

[← Referencing other calculations](<05_Referencing_other_calculations.md>) · [Use parameters in custom calculations →](<07_Use_parameters_in_custom_calculati.md>) · section 6/8 of [What are custom calculations?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to create and use custom calculations with AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the previously created **Cost per mile** calculated measure in a visualization.

Calculated measures automatically aggregate against the dimensions configured in your chart. This behavior is the same as how dimensions and measures work in metric views, where the aggregation adapts dynamically to the groupings you define in your visualization.

1. Click **Untitled page**. Then, place a new visualization widget on the page.
2. Use the visualization configuration panel to edit the settings as follows:
   - **Dataset**: Taxicab data
   - **Visualization**: Bar
   - **X axis**:
     - **Field**: dropoff\_zip
     - **Scale Type**: Categorical
     - **Transform**: None
   - **Y axis**:
     - Cost per mile

Note

Table visualizations support calculated dimensions, but do not support calculated measures.

The following image shows the chart.

![A bar chart showing cost per mile versus dropoff zipcode.](<../../_media/calculated_measure_chart_7939f9_cfa8b4.png>)

Visualizations with custom calculations automatically update when filters are applied. For example, adding a **pickup\_zip** filter will update the visualization to show only data matching the selected values.

## Edit a custom calculation

To edit a calculation:

1. Click the **Data** tab and then click the dataset associated with the calculation that you want to edit.
2. Click the **Schema** tab in the results panel.
3. **Measures** and **Dimensions** appear under the list of dataset fields. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu to the right of the calculation you want to edit. Then, click **Edit**.
4. In the **Edit custom calculation** panel, update the text fields that you want to edit. Then, click **Update**.

## Delete a custom calculation

To delete a calculation:

1. Click the **Data** tab and then click the dataset associated with the measure that you want to edit.
2. Click the **Schema** tab in the results panel.
3. The **Measures** section appears under the list of fields. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu to the right of the calculation that you want to edit. Then, click **Delete**.
4. Click **Delete** in the **Delete** dialog that appears.
