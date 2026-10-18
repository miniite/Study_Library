---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor/07_Export_job_run_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor Lakeflow Jobs - Export job run results

[← View and run a job created with Declarative Automation Bundles](<06_View_and_run_a_job_created_with_De.md>) · [overview ↑](<_index.md>) · section 7/7 of [Monitor Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Monitor Lakeflow Jobs in the Azure Databricks UI: view jobs and runs, inspect run details and run status, view task run history, and export run results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor](https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can export notebook run results and job run logs for all job types.

### Export notebook run results

You can persist job runs by exporting their results. For notebook job runs, you can [export](<../../20_Notebooks/notebook_export_import.md#export-notebook>) a rendered notebook that can later be [imported](<../../20_Notebooks/notebook_export_import.md#import-notebook>) into your Azure Databricks workspace.

To export notebook run results for a job with a single task:

1. On the job detail page, click the **View Details** link for the run in the **Run** column of the **Completed Runs (past 60 days)** table.
2. Click **Export to HTML**.

To export notebook run results for a job with multiple tasks:

1. On the job detail page, click the **View Details** link for the run in the **Run** column of the **Completed Runs (past 60 days)** table.
2. Click the notebook task to export.
3. Click **Export to HTML**.

Note

Exporting a run to HTML captures the notebook source and cell outputs as a static file. For an eligible serverless compute notebook run, you can instead restore the run's Python variables and Spark session into a new interactive notebook to debug or explore without rerunning the job. See [Session restore for serverless jobs](<../../20_Notebooks/schedule_notebook_jobs.md#session-restore-serverless-jobs>).

### Export job run logs

You can also export the logs for your job run. You can set up your job to automatically deliver logs to DBFS while configuring jobs compute (see [Compute configuration reference](<../../18_Compute/configure/_index.md>)) or through the Job API. See the `new_cluster.cluster_log_conf` object in the request body passed to the [Create a new job](https://docs.databricks.com/api/workspace/jobs) operation (`POST /jobs/create`) in the Jobs API.
