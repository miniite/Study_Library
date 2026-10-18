---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor Lakeflow Jobs

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor Lakeflow Jobs in the Azure Databricks UI: view jobs and runs, inspect run details and run status, view task run history, and export run results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor](https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure Databricks UI lets you view the jobs you have access to, browse a history of runs for each job, and inspect the details of individual job runs. To configure notifications for jobs, see [Add notifications on a job](<../notifications.md>).

To learn about using the Databricks CLI to view jobs and run jobs, run the CLI commands `databricks jobs list -h`, `databricks jobs get -h`, and `databricks jobs run-now -h`. To learn about using the Jobs API, see the [Jobs API](https://docs.databricks.com/api/workspace/jobs).

If you have access to the `system.lakeflow` schema, you can also view and query records of job runs and tasks from across your account. See [Jobs system table reference](<../../25_Administration/jobs/_index.md>). You can also join the jobs system tables with billing tables to monitor the cost of jobs across your account. See [Monitor job costs & performance with system tables](<../../25_Administration/jobs_cost/_index.md>).

## Sections (read in order)

1. [View jobs and pipelines](<01_View_jobs_and_pipelines.md>)
2. [View recent runs across all jobs and pipelines](<02_View_recent_runs_across_all_jobs_a.md>)
3. [View runs for a single job](<03_View_runs_for_a_single_job.md>)
4. [View job run details](<04_View_job_run_details.md>)
5. [How Azure Databricks determines job run status](<05_How_Azure_Databricks_determines_jo.md>)
6. [View and run a job created with Declarative Automation Bundles](<06_View_and_run_a_job_created_with_De.md>)
7. [Export job run results](<07_Export_job_run_results.md>)
