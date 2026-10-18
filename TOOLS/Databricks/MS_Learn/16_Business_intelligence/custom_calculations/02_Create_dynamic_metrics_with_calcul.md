---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_calculations/02_Create_dynamic_metrics_with_calcul"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are custom calculations? - Create dynamic metrics with calculated measures

[← Why use custom calculations?](<01_Why_use_custom_calculations.md>) · [Define calculations over a window →](<03_Define_calculations_over_a_window.md>) · section 2/8 of [What are custom calculations?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to create and use custom calculations with AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Suppose you have the following dataset:

| Item | Region | Price | Cost | Date |
| --- | --- | --- | --- | --- |
| Apples | USA | 30 | 15 | 2024-01-01 |
| Apples | Canada | 20 | 10 | 2024-01-01 |
| Oranges | USA | 20 | 15 | 2024-01-02 |
| Oranges | Canada | 15 | 10 | 2024-01-02 |

You want to visualize profit margin by region. Without custom calculations, you would need to create a new dataset with a `margin` column:

| Region | Margin |
| --- | --- |
| USA | 0.40 |
| Canada | 0.43 |

While this approach works, the new dataset is static and might only support a single visualization. Filters applied to the original dataset do not affect the new dataset without additional manual adjustments.

With custom calculations, you can express the profit margin as an aggregation using the following formula:

```sql
(SUM(Price) - SUM(Cost)) / SUM(Price)
```

This measure is dynamic. When used in a visualization, it automatically updates to reflect the visualization's groupings. For example, the same measure above can be used to visualize profit margin by `Region` or by `Item`, depending on what is selected in the visualization.

## Define unaggregated values with calculated dimensions

Calculated dimensions let you define unaggregated values or lightweight transformations without changing the source dataset. This is helpful when you want to organize or reformat data for visualization.

For example, to analyze age trends by age group instead of individual ages, you can define a custom `age_group` dimension using the following expression:

```sql
CASE
   WHEN age < 18 THEN '<18'
   WHEN age >= 18 AND age < 25 THEN '18–24'
   WHEN age >= 25 AND age < 35 THEN '25–34'
   WHEN age >= 35 AND age < 45 THEN '35–44'
   WHEN age >= 45 AND age < 55 THEN '45–54'
   WHEN age >= 55 AND age < 65 THEN '55–64'
   WHEN age >= 65 THEN '65+'
END
```
