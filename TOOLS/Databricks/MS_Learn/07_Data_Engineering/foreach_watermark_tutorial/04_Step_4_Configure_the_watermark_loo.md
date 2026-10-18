---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_watermark_tutorial/04_Step_4_Configure_the_watermark_loo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables incrementally with a For each task - Step 4: Configure the watermark lookup task

[← Step 2: Write the copy notebook](<03_Step_2_Write_the_copy_notebook.md>) · [Step 5: Configure the `For each` task →](<05_Step_5_Configure_the_For_each_task.md>) · section 4/7 of [Copy multiple tables incrementally with a For each task](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Incrementally copy data from multiple tables using a watermark control table and a For each task in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The SQL task reads the control table and makes the result available to the `For each` task. Because the query declares the `catalog` and `schema` variables that locate the control table, it must run as a multi-statement SQL file rather than in the task's inline **SQL** field.

1. Create a SQL file in your workspace, such as `/Workspace/Users/<username>/read_watermarks.sql`, with the following content. Set `catalog` and `schema` to the same values you used in Step 1:

   ```sql
   DECLARE OR REPLACE VARIABLE catalog STRING DEFAULT 'main';
   DECLARE OR REPLACE VARIABLE schema  STRING DEFAULT 'example_output';

   SELECT source_table, target_table, watermark_column, last_watermark
   FROM IDENTIFIER(catalog || '.' || schema || '.watermarks');
   ```
2. In the job, click **Add task**.
3. Set **Task name** to `read_watermarks`.
4. Set **Type** to **SQL**, then set **SQL task** to **File**.
5. Set **Path** to the SQL file you created.
6. Set **SQL warehouse** to a warehouse in your workspace.
7. Click **Create task**.

When this task runs, Azure Databricks captures the result as a JSON array in `tasks.read_watermarks.output.rows`. After an initial full load, each `last_watermark` reflects the most recent row copied from that source:

```json
[
  {
    "source_table": "samples.wanderbricks.users",
    "target_table": "main.example_output.users",
    "watermark_column": "created_at",
    "last_watermark": "2025-07-30T23:05:18.000Z"
  },
  {
    "source_table": "samples.wanderbricks.properties",
    "target_table": "main.example_output.properties",
    "watermark_column": "created_at",
    "last_watermark": "2025-07-30T00:00:00.000Z"
  }
]
```
