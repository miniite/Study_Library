---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_watermark_tutorial/06_Step_6_Run_the_job_and_verify"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables incrementally with a For each task - Step 6: Run the job and verify

[← Step 5: Configure the `For each` task](<05_Step_5_Configure_the_For_each_task.md>) · [Extend the pattern →](<07_Extend_the_pattern.md>) · section 6/7 of [Copy multiple tables incrementally with a For each task](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Incrementally copy data from multiple tables using a watermark control table and a For each task in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Click **Run now** to trigger the job.
2. On the job run page, click the `copy_tables` node to expand the `For each` task.
3. The run page shows a table of iterations (one row per source table), each displaying its status, start time, and duration.
4. Click any iteration to view the notebook output and confirm the row count and watermark update.

To confirm the watermark advanced, run the following query after the job completes. Set `catalog` and `schema` to the same values you used in the previous steps:

```sql
DECLARE OR REPLACE VARIABLE catalog STRING DEFAULT 'main';
DECLARE OR REPLACE VARIABLE schema  STRING DEFAULT 'example_output';

SELECT source_table, last_watermark
FROM IDENTIFIER(catalog || '.' || schema || '.watermarks');
```

Each `last_watermark` value should now reflect the timestamp of the most recently copied row. If a value is still `1970-01-01`, the source table contained no rows matching the filter, or the copy task encountered an error. Check the task run output for details.
