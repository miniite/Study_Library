---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/custom_calculations/07_Use_parameters_in_custom_calculati"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are custom calculations? - Use parameters in custom calculations

[← Use a custom calculation in a visualization](<06_Use_a_custom_calculation_in_a_visu.md>) · [Examples →](<08_Examples.md>) · section 7/8 of [What are custom calculations?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Learn how to create and use custom calculations with AI/BI dashboards.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/data-modeling/custom-calculations/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can reference [parameters](<../parameters/_index.md>) directly in custom calculations using the `:keyword` syntax. Parameters enable you to dynamically change measures and dimensions.

For example, consider a dataset with a column of user ages. To create a dynamic definition of "adult", you could create a custom calculation using a parameter named `adult_age_threshold`:

```sql
CASE
  WHEN age > :adult_age_threshold THEN "adult"
END
```

Where `:adult_age_threshold` is a parameter with a numeric data type. On the dashboard, users can set the `:adult_age_threshold` parameter dynamically, which updates the dimension.

A custom calculation that references a parameter inherits the parameter's data type, so downstream widgets interpret it correctly without additional configuration.

Custom calculations that use parameters work with filter widgets. When a user selects a value, the custom calculation updates automatically. The selected parameter is also saved in the URL, so bookmarked or shared links keep the same filter settings when the dashboard opens.

## Limitations

To use custom calculations, the following must be true:

- Columns used in the expression must belong to the same dataset.
- Expressions that reference external tables or data sources aren't supported and might fail or return unexpected results.

## Supported functions

For a complete reference of all supported functions for custom calculations, see [Custom calculation function reference](<../function_reference/_index.md>). Attempting to use an unsupported function results in an error.
