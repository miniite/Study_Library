---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_job/04_Configure_thresholds_for_job_run_d"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit Lakeflow Jobs - Configure thresholds for job run duration or streaming backlog metrics

[← Rename, clone, or delete a job](<03_Rename_clone_or_delete_a_job.md>) · [Enable queueing of job runs →](<05_Enable_queueing_of_job_runs.md>) · section 4/5 of [Configure and edit Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Create, configure, and edit Lakeflow Jobs in the workspace UI: set schedules and triggers, control flow, parameters, tags, compute, and concurrency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Streaming observability for Lakeflow Jobs is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can configure optional thresholds for job run duration or streaming backlog metrics. To configure duration or streaming metric thresholds, click **Duration and streaming backlog thresholds** in the **Job details** pane.

To configure job duration thresholds, including expected and maximum completion times for the job, select **Run duration** in the **Metric** drop-down menu. Enter a duration in the **Warning** field to configure the job's expected completion time. If the job exceeds this threshold, an event is triggered. You can use this event to notify when a job is running slowly. See [Configure notifications for slow jobs](<../notifications.md#configure-duration-warning>). To configure a maximum completion time for a job, enter the maximum duration in the **Timeout** field. If the job does not complete in this time, Azure Databricks sets its status to “Timed Out”.

To configure a threshold for a streaming backlog metric, select the metric in the **Metric** drop-down menu and enter a value for the threshold. To learn about the specific metrics supported by a streaming source, see [View metrics for streaming tasks](<../diagnose_job_performance/_index.md>).

If an event is triggered because a threshold is exceeded, you can use the event to send a notification. See [Configure notifications for slow jobs](<../notifications.md#configure-duration-warning>).

Note

Streaming backlog thresholds aren't supported for pipeline tasks. See [Streaming backlog alerts and pipeline tasks](<../pipeline/_index.md>).

You can optionally specify duration thresholds for tasks. See [Configure thresholds for task run duration or streaming backlog metrics](<../configure_task/_index.md>).
