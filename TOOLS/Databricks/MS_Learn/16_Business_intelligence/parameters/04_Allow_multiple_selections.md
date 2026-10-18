---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/parameters/04_Allow_multiple_selections"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with dashboard parameters - Allow multiple selections

[← Set a default parameter value](<03_Set_a_default_parameter_value.md>) · [Apply date range parameters →](<05_Apply_date_range_parameters.md>) · section 4/8 of [Work with dashboard parameters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Make dashboards interactive using parameters. Enable viewers to input specific values into dataset queries at runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Queries that allow multiple selections must include an `ARRAY_CONTAINS` function in the query.

The following example shows a SQL query that allows you to select multiple values to insert into the query at runtime. The `WHERE` clause uses the `ARRAY_CONTAINS` function with an additional `NULL` check. The parameter must be set to hold multiple values so that it can be inserted into the query as an array.

When the query runs:

- If specific values are selected, each row is evaluated and all rows where `l_quantity` matches at least one value in `:parameter` are included in the result set.
- If "All" is selected, the parameter is `NULL` and all rows are returned (no filtering is applied).

```sql
SELECT
  *
FROM
  samples.tpch.lineitem
WHERE array_contains(:parameter, l_quantity) OR :parameter IS NULL
```

To set default values:

1. Write a dataset query that uses the `ARRAY_CONTAINS` function to filter rows based on a list of values.
2. Click ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) the gear icon next to the parameter name. Select **Allow multiple selections**.

   Note

   This step allows the parameter to be inserted into the query as an array. If the `ARRAY_CONTAINS` function is used without enabling multiple selections, an error occurs.
3. Type a value into the text field under the display name. You can enter more than one value. Select the current value before entering the next one.

![Default values are set in the editor. Multiple values are selected and separated by a space.](<../../_media/multi_select_default_values_eae764_0ab64f.png>)
