---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_calculations/01_Why_use_custom_calculations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are custom calculations? - Why use custom calculations?

[← overview](<_index.md>) · [Create dynamic metrics with calculated measures →](<02_Create_dynamic_metrics_with_calcul.md>) · section 1/8 of [What are custom calculations?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to create and use custom calculations with AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Custom calculations allow you to create and visualize new fields from existing dashboard datasets without changing the source SQL. You can define up to 200 custom calculations per dataset.

Custom calculations are one of the following types:

- **Calculated measures**: Aggregated values such as total sales or average cost. Calculated measures can use the `AGGREGATE OVER` command to compute values across time ranges.
- **Calculated dimensions**: Unaggregated values or transformations such as categorizing age ranges or formatting strings.

Custom calculations behave similarly to metric views, but are scoped to the dataset and dashboard where they are defined. To define custom metrics that can be used with other data assets, see [Unity Catalog metric views](<../../27_Unity_Catalog/metric_views.md>).
