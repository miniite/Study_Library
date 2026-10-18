---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/parameters/03_Set_a_default_parameter_value"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with dashboard parameters - Set a default parameter value

[← Edit a query parameter](<02_Edit_a_query_parameter.md>) · [Allow multiple selections →](<04_Allow_multiple_selections.md>) · section 3/8 of [Work with dashboard parameters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Make dashboards interactive using parameters. Enable viewers to input specific values into dataset queries at runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To test your query, type a default value into the text field under the parameter name and run the query. This applies the parameter value so you can preview the results and confirm that the query runs as expected. Running the query also saves the default value.

When you use the parameter in a filter widget, the default value from the **Data** tab is used unless the widget specifies a different default. See [Use dashboard filters](<../filters/_index.md>).

Dashboard authors should confirm that parameterized queries run successfully with the selected default values on the dataset tab. Azure Databricks queries the dataset schema to populate the widget configuration editor. In some cases, particularly with parameterized queries that use the `IDENTIFIER` clause, the dataset query can fail to run with the default parameter values, even though it would succeed when a user selects a value at runtime.
