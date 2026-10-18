---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_sql_lookup_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a control table to drive a For each job

**Learn page, split into 6 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Scale data ingestion across hundreds of sources using a metadata-driven control table with SQL and For each tasks in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you run the same processing across many inputs, such as markets, source tables, customers, or date partitions, hardcoding that list in your job means editing code and redeploying every time the list changes. Instead, store the list in a *control table* that the job reads at run time. To add or remove work, you update a row in the table, and the next job run picks up the change without edits to the job itself. This is a *metadata-driven* pattern: the data, not the code, controls what the job processes.

This tutorial builds a job that uses this pattern on the preinstalled [Wanderbricks sample dataset](<../../06_Data_guides/wanderbricks_dataset.md>), so you can run it end to end without creating any source data. The scenario is a vacation-rental platform that runs the same price analysis for each *property segment* (such as `Ski Resort` or `Urban Year-Round`). A control table lists the segments to analyze, a SQL task reads that table, and a `For each` task runs the analysis one time per segment, in parallel.

## Sections (read in order)

1. [How the control-table job works](<01_How_the_control_table_job_works.md>)
2. [Step 1: Create the control table](<02_Step_1_Create_the_control_table.md>)
3. [Step 2: Write the analysis logic](<03_Step_2_Write_the_analysis_logic.md>)
4. [Step 3: Create the lookup query](<04_Step_3_Create_the_lookup_query.md>)
5. [Step 4: Create and configure the job](<05_Step_4_Create_and_configure_the_jo.md>)
6. [Extend the pattern](<06_Extend_the_pattern.md>)
