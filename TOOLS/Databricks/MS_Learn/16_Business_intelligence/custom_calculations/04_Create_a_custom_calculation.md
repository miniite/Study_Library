---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_calculations/04_Create_a_custom_calculation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are custom calculations? - Create a custom calculation

[← Define calculations over a window](<03_Define_calculations_over_a_window.md>) · [Referencing other calculations →](<05_Referencing_other_calculations.md>) · section 4/8 of [What are custom calculations?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to create and use custom calculations with AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This example creates a calculated measure based on the `samples.nyctaxi.trips` dataset. It assumes general knowledge about how to work with AI/BI dashboards. If you are unfamiliar with authoring AI/BI dashboards, see [Create a dashboard](<../create_dashboard/_index.md>) to get started.

1. Open an existing dataset or create a new one.
2. Click **+ Add custom calculation**.

   ![The custom calculation button is highlighted in the upper-right corner of the results panel.](<../../_media/calc_measures_button_cac0fb_ce9ec1.png>)
3. A **Create Calculation** panel opens on the right side of the screen. In the **Name** text field, enter **Cost per mile**.
4. (Optional) In the **Comment** text field, enter "Uses the fare amount and trip distance to calculate cost per mile."
5. In the **Expression** field, enter the following:

   ```sql
   try_divide(SUM(fare_amount), SUM(trip_distance))
   ```
6. Click **Create**.

![The custom calculations editor with the values from instructions filled in.](<../../_media/calc_measures_editor_cd461f_bace54.png>)
