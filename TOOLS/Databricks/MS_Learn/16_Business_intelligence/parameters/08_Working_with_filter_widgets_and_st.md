---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/parameters/08_Working_with_filter_widgets_and_st"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with dashboard parameters - Working with filter widgets and static parameters

[← Static widget parameters](<07_Static_widget_parameters.md>) · [overview ↑](<_index.md>) · section 8/8 of [Work with dashboard parameters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Make dashboards interactive using parameters. Enable viewers to input specific values into dataset queries at runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Parameters are fixed values substituted into a query at runtime. If two or more references to the same parameter are set with different values when your dashboard updates, visualization widgets display an error indicating which parameter has conflicting values. This can occur when multiple filter widgets use the same parameter or when a static parameter conflicts with a filter widget that allows viewer selection.

You could use a pattern like the one in the following example to set fallback values for different parameters in the same query.

```sql
CASE WHEN :static_param != 'All' THEN :static_param ELSE :dash_param END
```

In this example, `:static_param` refers to a static parameter, which should be set to 'All' in both the visualization widget and dataset editor. The parameter `:dash_param` is a dynamic value that is controlled by a filter widget on the dashboard canvas. This statement checks for a value provided as a static parameter. If none is set, it falls back to a viewer-selected dashboard parameter value.

## Include parameters in the URL

Parameter settings are stored in the URL, allowing users to bookmark it to maintain their dashboard's state, including pre-set filters and parameters, or to share it with others to apply the same filters and parameters consistently.

## Dashboard parameters vs. Mustache query parameters

Dashboard parameters use the same syntax as named parameter markers. See [Named parameter markers](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-parameter-marker#named-parameter-markers). Dashboards do not support Mustache style parameters.

## Dashboard parameters vs. notebook widget parameters

AI/BI dashboard parameters and notebook widget parameters serve different purposes and are not interchangeable:

- **Dashboard parameters** (this page): Used to filter data in dashboard datasets at runtime. They are defined in a dashboard's **Data** tab and exposed to viewers through filter widgets on the canvas.
- **Notebook widget parameters**: Used to pass values to notebook cells interactively, configured with `dbutils.widgets`. These are scoped to notebooks and cannot be referenced in AI/BI dashboards.

If you are building dashboards that query notebook-backed data, note that dashboard parameters control filtering at the dataset query level, not at the notebook execution level.

## Syntax examples

Common uses for parameters include inserting dates, numbers, text, database objects, and values from JSON strings. For examples that demonstrate how to use parameters in these cases, see [Named parameter syntax examples](<../../09_Data_warehousing/query_parameters.md#named-parameter-syntax-examples>).

Important

Enabling viewers to access data through parameter selections like table or catalog names could lead to accidental exposure of sensitive information. If you're publishing a dashboard with these options, Azure Databricks recommends not embedding credentials in the published dashboard.
