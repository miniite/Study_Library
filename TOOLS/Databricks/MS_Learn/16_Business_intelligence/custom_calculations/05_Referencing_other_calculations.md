---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_calculations/05_Referencing_other_calculations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are custom calculations? - Referencing other calculations

[← Create a custom calculation](<04_Create_a_custom_calculation.md>) · [Use a custom calculation in a visualization →](<06_Use_a_custom_calculation_in_a_visu.md>) · section 5/8 of [What are custom calculations?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn how to create and use custom calculations with AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Custom calculations can reference other custom calculations defined in the same dataset. This allows you to build complex metrics by composing simpler calculations, promoting reusability and maintainability.

When referencing another custom calculation, use its name directly in your expression as if it were a column in the dataset.

For example, suppose you've created these calculated measures:

- **total\_revenue**: `SUM(sale_amount)`
- **total\_cost**: `SUM(cost_amount)`

You can create a third calculated measure that references both:

- **profit\_margin**: `(MEASURE(total_revenue) - MEASURE(total_cost)) / MEASURE(total_revenue)`

Note

- You can only reference calculations in the same dataset.
- Circular references aren't allowed (calculation A can't reference calculation B if B references A).
- Referenced calculations must be created before they can be used in other expressions.

## Add custom calculations to a metric view

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can define custom calculations on top of a dataset created by a metric view. Only the **Results Table** and **Schema** are shown when you open the dataset. Click **Custom Calculation** to define a new custom calculation. To define additional custom metrics that other data assets can use, make changes to the view definition. See [Unity Catalog metric views](<../../27_Unity_Catalog/metric_views.md>).

To define a new metric view from the dashboard dataset editor, see [Export as a metric view](<../datasets/_index.md>).

## View the schema

Click the **Schema** tab in the results panel to view the custom calculation and its associated comment.

Calculated measures are listed in the **Measures** section and marked by a ![Calculated measure icon](<../../_media/calculated_measure_icon_339743_7dfa45.png>) fx. The value associated with a calculated measure is dynamically calculated when you set the `GROUP BY` in a visualization. You cannot see the value in the results table. Calculated dimensions appear in the **Dimensions** section.

![A calculated measure appears in the schema tab.](<../../_media/finished_calc_measure_b924bd_d0e7e6.png>)
