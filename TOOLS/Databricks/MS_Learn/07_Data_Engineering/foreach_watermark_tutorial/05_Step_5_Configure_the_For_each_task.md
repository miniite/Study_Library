---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_watermark_tutorial/05_Step_5_Configure_the_For_each_task"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables incrementally with a For each task - Step 5: Configure the `For each` task

[← Step 4: Configure the watermark lookup task](<04_Step_4_Configure_the_watermark_loo.md>) · [Step 6: Run the job and verify →](<06_Step_6_Run_the_job_and_verify.md>) · section 5/7 of [Copy multiple tables incrementally with a For each task](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Incrementally copy data from multiple tables using a watermark control table and a For each task in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `For each` task reads the SQL output and launches one nested task run per source table.

1. Click **Add task** and set **Depends on** to `read_watermarks`.
2. Set **Task name** to `copy_tables`.
3. Set **Type** to **For each**.
4. In the **Inputs** field, enter:

   ```
   {{tasks.read_watermarks.output.rows}}
   ```
5. Set **Concurrency** to `2` to copy two tables at a time. Increase this value if your warehouse can support higher parallelism.
6. Click **Add a task to loop over** to configure the nested task.
7. Set **Task name** to `copy_incremental`.
8. Set **Type** to **Notebook**.
9. Set **Path** to the path of the notebook you created in Step 2.
10. Click **Parameters**, then click **Add** to add each of the following parameters:

    | Key | Value |
    | --- | --- |
    | `catalog` | `main` |
    | `schema` | `example_output` |
    | `source_table` | `{{input.source_table}}` |
    | `target_table` | `{{input.target_table}}` |
    | `watermark_column` | `{{input.watermark_column}}` |
    | `last_watermark` | `{{input.last_watermark}}` |

    Set `catalog` and `schema` to the same values you used in Step 1 so the notebook advances the control table the SQL task reads. Each `{{input.<key>}}` reference resolves to the corresponding field from the current iteration's row.
11. Click **Create task**.
