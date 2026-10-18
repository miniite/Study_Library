---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/parameters/05_Apply_date_range_parameters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with dashboard parameters - Apply date range parameters

[← Allow multiple selections](<04_Allow_multiple_selections.md>) · [Query-based parameters →](<06_Query_based_parameters.md>) · section 5/8 of [Work with dashboard parameters](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Make dashboards interactive using parameters. Enable viewers to input specific values into dataset queries at runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters](https://learn.microsoft.com/en-us/azure/databricks/dashboards/manage/filters/parameters); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use parameters to define a range and return only results within that range. When you choose one of the following parameter types, you create two parameters that are designated by `.min` and `.max` suffixes:

- Date Range
- Date and Time Range

The following example shows a SQL query that creates a date range parameter named `date_param`. The `OR :date_param IS NULL` condition handles the case when a viewer selects **All**, which sets the parameter to `null` and returns all rows.

```sql
SELECT * FROM samples.tpch.lineitem
WHERE l_shipdate BETWEEN :date_param.min AND :date_param.max
  OR :date_param IS NULL
```

To create a date range parameter:

1. Click **Add parameter**.
2. Click ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) next to the parameter name. Enter the **Keyword** and **Display name**. Do not include `.min` or `.max` suffixes.
3. Choose **Date Range** or **Date and Time Range** as the **Type**.
4. Insert a `WHERE` clause that defines the range into your query. To define the range, use a `BETWEEN` clause with `.min` and `.max` values and include an `OR :parameter IS NULL` condition to handle **All** selections. For example:

   ```sql
    WHERE date_col BETWEEN :date_param.min AND :date_param.max
      OR :date_param IS NULL
   ```
5. Enter default date values and run the query to test it. Use the calendar icon to choose preset options like last week or last month.

### Specify a relative date range

To set a relative date range as the default parameter value, type the expression directly into the default value field instead of selecting from the calendar. Use the following syntax to express the last `n` days:

```
now-{n}d/d
```

- `{n}`: The number of days to go back from today.
- `/d`: Rounds the result to the start of the day.

For example, to configure a default range of the last 30 days, set the `.min` value to `now-30d/d` and the `.max` value to `now/d`.

## Use parameters in custom calculations

You can reference parameters directly in custom calculations using the `:keyword` syntax. See [Use parameters in custom calculations](<../custom_calculations/_index.md>).
