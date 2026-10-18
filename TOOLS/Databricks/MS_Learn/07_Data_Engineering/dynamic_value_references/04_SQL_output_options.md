---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/dynamic_value_references/04_SQL_output_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamic value references - SQL output options

[← Options for date and time values](<03_Options_for_date_and_time_values.md>) · [Deprecated dynamic value references →](<05_Deprecated_dynamic_value_reference.md>) · section 4/5 of [Dynamic value references](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use dynamic value references in Lakeflow Jobs to pass job run context, such as the job ID, run ID, start time, parameters, and task state, into a job's tasks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references](https://learn.microsoft.com/en-us/azure/databricks/jobs/dynamic-value-references); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can access the output of an upstream SQL task using dynamic values.

For example, if you have a SQL task called `sales_by_year` with the following SQL, it creates output based on the final `SELECT` statement.

```sql
-- Generate example data
CREATE OR REPLACE TEMP VIEW example_sales AS
SELECT * FROM VALUES
  (2020, 12),
  (2021, 23),
  (2022, 47),
  (2023, 15),
  (2024, 22)
AS example_sales(sales_year, num_sales);

-- Query example data
SELECT sales_year, num_sales FROM example_sales;
```

You can reference the output in a downstream task by creating task configuration using a `{{tasks.<task_name>.output.<argument>}}` dynamic value.

In `For each` tasks, the rows are sent iteratively to the nested task. In this example, if you were to set the **Inputs** of a `For each` task to `{{tasks.sales_by_year.output.rows}}`, then in the nested task, you can use the syntax `{{input.<column_alias>}}` to iteratively send the row values as parameters. In the nested task configuration, you could create two parameters with the key-value pairs `year`:`{{input.sales_year}}`, and `sales`:`{{input.num_sales}}`. Assuming the nested task is a SQL task, you could reference the values in your code with a query such as the following.

```sql
-- Example: access data from previous query:
SELECT concat('In ', :year, ' we had ', :sales, ' sales.')
```

For more information about `For each` tasks and their nested tasks, see [Use a `For each` task to run another task in a loop](<../for_each.md>).

Note

The SQL query output is retained for 7 days. If the job is paused (for example, on failure), then resumed more than 7 days later, the SQL query output is not available.
