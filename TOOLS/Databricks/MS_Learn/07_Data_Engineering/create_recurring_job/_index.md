---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/create_recurring_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a recurring query with backfill support using Lakeflow Jobs

**Learn page, split into 3 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job)

<!-- explainer:start -->
> **From Microsoft Learn** - Set up a recurring, parameterized query with backfill support in Lakeflow Jobs by scheduling a SQL query that processes a daily time range.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/create-recurring-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A common scenario is a query that is run on a regular schedule with a job orchestrating it. For example, at the end of each day, a query is run to update a system based on that day's changes to source datasets. This tutorial takes you through creating a query with parameters that identify the time frame to import data for, and then creating a job to schedule that query to run daily.

The query and parameters created in this tutorial match best practices, and are set up to allow you to run a [backfill job](<../backfill_jobs.md>) later, if needed.

## Sections (read in order)

1. [Prerequisite + Step 1: Create a query](<01_Prerequisite_Step_1_Create_a_query.md>)
2. [Step 2: Create a job to schedule the query](<02_Step_2_Create_a_job_to_schedule_th.md>)
3. [Step 3: Run a backfill for older data](<03_Step_3_Run_a_backfill_for_older_da.md>)
