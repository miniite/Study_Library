---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_task/04_Advanced_task_settings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit tasks in Lakeflow Jobs - Advanced task settings

[← Disable a task](<03_Disable_a_task.md>) · [overview ↑](<_index.md>) · section 4/4 of [Configure and edit tasks in Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Create, configure, and edit tasks in a Lakeflow Job in the workspace UI, including task types, retries, and run-duration thresholds.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-task); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following advanced settings control retries for failed tasks and timeout policies for unresponsive tasks.

Note

You can set notifications at the task or job level. See [Add notifications on a job](<../notifications.md>).

### Set a retry policy

The default setting for task retries depends on the job configuration. For most configurations, the default setting does not retry any tasks on task failure.

Serverless jobs auto-optimize retries by default. See [Configure serverless compute auto-optimization to disallow retries](<../run_serverless_jobs/_index.md>)

Continuous jobs use an exponential backoff retry policy. See [Failure handling for continuous jobs](<../continuous.md#exponential-backoff>).

To configure a policy that determines when and how many times failed task runs are retried, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add** next to **Retries**.

The retry interval is calculated in milliseconds between the start of the failed run and the subsequent retry run.

Note

If you configure both **Timeout** and **Retries**, the timeout applies to each retry.

### Configure thresholds for task run duration or streaming backlog metrics

Important

Streaming observability for Lakeflow Jobs is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

You can configure optional thresholds for task run duration or streaming backlog metrics. To configure duration thresholds or streaming metric thresholds, click **Metric thresholds** in the task configuration panel.

To configure task duration thresholds, including expected and maximum completion times for the task, select **Run duration** in the **Metric** drop-down menu. Enter a duration in the **Warning** field to configure the task's expected completion time. If the task run exceeds this threshold, an event is triggered. To configure a maximum completion time for a task, enter the maximum duration in the **Timeout** field. If the task does not complete in this time, Azure Databricks sets its status to “Timed Out”.

To configure a threshold for a streaming backlog metric, select the metric in the **Metric** drop-down menu and enter a value for the threshold. To learn about the specific metrics supported by a streaming source, see [View metrics for streaming tasks](<../diagnose_job_performance/_index.md>).

If an event is triggered because a threshold is exceeded, you can use the event to send a notification. See [Configure notifications for slow jobs](<../notifications.md#configure-duration-warning>).

Note

Streaming backlog thresholds aren't supported for pipeline tasks. See [Streaming backlog alerts and pipeline tasks](<../pipeline/_index.md>).
