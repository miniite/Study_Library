---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/configure_job/05_Enable_queueing_of_job_runs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure and edit Lakeflow Jobs - Enable queueing of job runs

[← Configure thresholds for job run duration or streaming backlog metrics](<04_Configure_thresholds_for_job_run_d.md>) · [overview ↑](<_index.md>) · section 5/5 of [Configure and edit Lakeflow Jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Create, configure, and edit Lakeflow Jobs in the workspace UI: set schedules and triggers, control flow, parameters, tags, compute, and concurrency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job](https://learn.microsoft.com/en-us/azure/databricks/jobs/configure-job); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Queueing is enabled by default for jobs created through the UI after April 15, 2024.

To prevent runs of a job from being skipped because of concurrency limits, you can enable queueing for the job. When queueing is enabled, the run is queued for up to 48 hours if resources are unavailable for a job run. When capacity is available, the job run is dequeued and run. Queued runs are displayed in the [runs list for the job](<../monitor/_index.md>) and the [recent job runs list](<../monitor/_index.md>).

A run is queued when one of the following limits is reached:

- The maximum concurrent active runs in the workspace.
- The maximum concurrent `Run Job` task runs in the workspace.
- The maximum concurrent runs of the job.

Queueing is a job-level property that queues runs only for that job.

To enable or disable queueing, click **Advanced settings** and click the **Queue** toggle button in the **Job details** side pane.

## Configure maximum concurrent runs

By default, the maximum concurrent runs for all new jobs is 1.

Click **Edit concurrent runs** under **Advanced settings** to set this job's maximum number of parallel runs.

Azure Databricks skips the run if the job has already reached its maximum number of active runs when attempting to start a new run.

Set this value higher than 1 to allow multiple concurrent runs of the same job. This is useful, for example, if you trigger your job on a frequent schedule and want to enable consecutive runs to overlap or trigger multiple runs that differ by their input parameters.
