---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with dashboard parameters

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters)

<!-- explainer:start -->
> **From Microsoft Learn** - Make dashboards interactive using parameters. Enable viewers to input specific values into dataset queries at runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to use parameters on AI/BI dashboards. If you want to learn about field filters instead, see [Filter on fields](<../field_filters.md>).

AI/BI dashboard parameters let you substitute different values into dataset queries at runtime. This allows you to filter data by criteria such as dates and product categories before data is aggregated in a SQL query, leading to more efficient querying and precise analysis. Parameters can be used with filter widgets to make dashboards interactive or with visualization widgets to make datasets easier to reuse.

Dashboard authors or editors add parameters to datasets and connect them to one or more widgets on the dashboard canvas. For static parameters set in visualization widgets, the values are set by the authors or editors. For parameters used in filter widgets, dashboard viewers can interact with the data by selecting values in filter widgets at runtime. This interaction reruns the associated queries and displays visualizations based on the filtered data.

## Sections (read in order)

1. [Choose between field filters and parameters](<01_Choose_between_field_filters_and_p.md>)
2. [Edit a query parameter](<02_Edit_a_query_parameter.md>)
3. [Set a default parameter value](<03_Set_a_default_parameter_value.md>)
4. [Allow multiple selections](<04_Allow_multiple_selections.md>)
5. [Apply date range parameters](<05_Apply_date_range_parameters.md>)
6. [Query-based parameters](<06_Query_based_parameters.md>)
7. [Static widget parameters](<07_Static_widget_parameters.md>)
8. [Working with filter widgets and static parameters](<08_Working_with_filter_widgets_and_st.md>)
