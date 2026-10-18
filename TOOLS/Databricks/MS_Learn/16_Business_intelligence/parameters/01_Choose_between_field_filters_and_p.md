---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/parameters/01_Choose_between_field_filters_and_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with dashboard parameters - Choose between field filters and parameters

[← overview](<_index.md>) · [Edit a query parameter →](<02_Edit_a_query_parameter.md>) · section 1/8 of [Work with dashboard parameters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Make dashboards interactive using parameters. Enable viewers to input specific values into dataset queries at runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Parameters directly modify the query, which can be powerful. Dataset field filters can also offer dashboard interactivity, more features, and better performance with large datasets than parameters. Field filters support cascading behavior by default: when one filter is applied, the options available in other filters automatically update to reflect compatible values. For more information, see [Should I filter on a field or a parameter?](<../filters/_index.md>).

## Add a parameter to a query

You must have at least CAN EDIT permissions on the draft dashboard to add a parameter to a dashboard dataset. You can add parameters directly to the dataset queries in the **Data** tab.

![Gif shows an example of the following steps.](<../../_media/add_param_4c6100_237117.gif>)

To add a parameter to a query:

1. Place your cursor where you want to place the parameter in your query.
2. Click **Add parameter** to insert a new parameter.

   This creates a new parameter with the default name `parameter`. To change the default name, replace it in the query editor. You can also add parameters by typing this syntax in the query editor.
