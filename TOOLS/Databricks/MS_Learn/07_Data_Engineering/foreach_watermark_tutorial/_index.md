---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_watermark_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables incrementally with a For each task

**Learn page, split into 7 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Incrementally copy data from multiple tables using a watermark control table and a For each task in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you need to copy data from many source tables into Unity Catalog tables on a schedule, copying all rows on every run is slow and expensive. Use a *watermark* to track the last-processed row for each table and copy only new rows on each run.

This tutorial shows you how to build a metadata-driven job that:

- Stores the list of source tables and their watermark state in a Delta control table
- Uses a `For each` task to process each table in parallel
- Copies only rows added since the last successful run
- Updates the watermark after each successful copy

## Sections (read in order)

1. [How the incremental copy job works](<01_How_the_incremental_copy_job_works.md>)
2. [Step 1: Create the watermark control table](<02_Step_1_Create_the_watermark_contro.md>)
3. [Step 2: Write the copy notebook](<03_Step_2_Write_the_copy_notebook.md>)
4. [Step 4: Configure the watermark lookup task](<04_Step_4_Configure_the_watermark_loo.md>)
5. [Step 5: Configure the `For each` task](<05_Step_5_Configure_the_For_each_task.md>)
6. [Step 6: Run the job and verify](<06_Step_6_Run_the_job_and_verify.md>)
7. [Extend the pattern](<07_Extend_the_pattern.md>)
