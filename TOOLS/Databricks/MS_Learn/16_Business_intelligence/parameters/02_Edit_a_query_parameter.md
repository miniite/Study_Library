---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/parameters/02_Edit_a_query_parameter"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with dashboard parameters - Edit a query parameter

[← Choose between field filters and parameters](<01_Choose_between_field_filters_and_p.md>) · [Set a default parameter value →](<03_Set_a_default_parameter_value.md>) · section 2/8 of [Work with dashboard parameters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Make dashboards interactive using parameters. Enable viewers to input specific values into dataset queries at runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To edit a parameter:

1. Click ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) next to the parameter name. A **Parameter details** dialog appears and includes the following configuration options:

   - **Keyword**: The keyword that represents the parameter in the query. This can only be changed by directly updating the text in the query.
   - **Display name**: The name in the filter editor. By default, the title is the same as the keyword.
   - **Type**: Supported types include **String**, **Date**, **Date and Time**, **Numeric**.

     - The default type is **String**.
     - The **Numeric** datatype allows you to specify between **Decimal** and **Integer**. The default numeric type is **Decimal**.
   - **Allow multiple selections**: Select the checkbox to allow users to choose multiple parameters at runtime.

     Note

     This selection might require an additional change to your query. See [Allow multiple selections](#multi-select).
2. Click another part of the UI to close the dialog.
