---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor/03_View_runs_for_a_single_job"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor Lakeflow Jobs - View runs for a single job

[← View recent runs across all jobs and pipelines](<02_View_recent_runs_across_all_jobs_a.md>) · [View job run details →](<04_View_job_run_details.md>) · section 3/7 of [Monitor Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Monitor Lakeflow Jobs in the Azure Databricks UI: view jobs and runs, inspect run details and run status, view task run history, and export run results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor](https://learn.microsoft.com/en-us/azure/databricks/jobs/monitor); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can view a list of currently running and recently completed runs for a job that you have access to, including runs started by external orchestration tools such as Apache Airflow or Azure Data Factory. To view the list of recent job runs:

1. In your Azure Databricks workspace's sidebar, click **Jobs & Pipelines**.
2. Optionally, select the **Jobs** and **Owned by me** filters.
3. Click your job's **Name** link.

   The **Runs** tab appears with matrix and list views of active and completed runs.

The matrix view shows a history of runs for the job, including each job task.

![Jobs matrix view.](<../../_media/jobs_matrix_view_7ff0f1_722180.png>)

The **Run total duration** row of the matrix displays the run's total duration and the run's state. To view details of the run, including the start time, duration, and status, hover over the bar in the **Run total duration** row.

Each cell in the **Tasks** row represents a task and the corresponding status of the task. To view details of each task, including the start time, duration, cluster, and status, hover over the cell for that task.

The job run and task run bars are color-coded to indicate the status of the run. Successful runs are green. Unsuccessful runs are red, skipped runs are pink, and waiting for retry is yellow. Pending, canceled, or timed out are grey. The height of the individual job run and task run bars visually indicates the run duration.

If you have configured an [expected completion time](<../configure_job/_index.md>), the matrix view displays a warning when the duration of a run exceeds the configured time.

By default, the runs list view displays the following:

- The start time for the run.
- The run identifier. See [Job run URL and ID](<../../05_Workspace_UI/workspace_details.md#job-run-url>) for how to find and share the run URL.
- Whether the run was triggered by a job schedule or an API request, or was manually started.
- The time elapsed for a currently running job or the total running time for a completed run. A warning is displayed if the duration exceeds a configured [expected completion time](<../configure_job/_index.md>).
- The status of the run, either **Queued**, **Pending**, **Running**, **Skipped**, **Succeeded**, **Succeeded with failures**, **Failed**, **Timed Out**, **Canceling**, or **Canceled**.
- The error code the run terminated with.
- The run parameters.

Currently active runs display a stop button. To stop all active and queued runs, select **Cancel runs** or **Cancel all queued runs** from the drop-down menu.

To access context-specific actions for the run, click the kebab menu ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) (for example, to stop an active run or delete a completed run).

To change the columns displayed in the runs list view, click ![Settings icon](<../../_media/settings_icon_4fbc28_e1b397.png>) and select or deselect columns.

To view [details for a job run](#job-run-details), click the link for the run in the **Start time** column in the runs list view. To view details for this job's most recent successful run, click **Go to the latest successful run**.

Azure Databricks maintains a history of your job runs for up to 60 days. If you need to preserve job runs, Databricks recommends exporting results before they expire. For more information, see [Export job run results](#export-job-runs).
