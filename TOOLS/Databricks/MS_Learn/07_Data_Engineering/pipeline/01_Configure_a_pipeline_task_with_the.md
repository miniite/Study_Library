---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/pipeline/01_Configure_a_pipeline_task_with_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline task for jobs - Configure a pipeline task with the Jobs UI

[← overview](<_index.md>) · [Run a pipeline continuously with a continuous job →](<02_Run_a_pipeline_continuously_with_a.md>) · section 1/3 of [Pipeline task for jobs](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Configure a pipeline task in a Lakeflow Job to run a pipeline as part of a workflow, on a schedule, or continuously with a job.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/pipeline); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow pipelines manage all configurations for source code and compute in the pipeline definition.

To add a pipeline to a job, complete the following steps:

1. Create and name a new task and select **pipeline** for the **Type**.
2. In the **Pipeline** drop-down menu, select an existing pipeline.
3. You can optionally trigger a full refresh on the pipeline.
4. You can optionally set parameter overrides in the **Parameters** field. See [Parameters](#parameters).
5. (Optional) To configure retries or run-duration and streaming-backlog thresholds, see  [Advanced task settings](<../configure_task/_index.md>).

Note

You can also create a new ingestion pipeline when creating a task by choosing ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New ingestion pipeline** from the **Add task** pane or the tasks **Type** drop-down.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<../configure_task/_index.md>).

### Streaming backlog alerts and pipeline tasks

Streaming backlog metric thresholds and notifications aren't supported for pipeline tasks. To monitor a pipeline's streaming backlog, use one of the following instead:

- A Databricks SQL alert that queries the pipeline event log. See [Databricks SQL alerts](<../../09_Data_warehousing/alerts.md>) and [Pipeline event log](<../monitor_event_logs/_index.md>).
- A pipeline event hook. See [Define custom monitoring of pipelines with event hooks](<../event_hooks.md>).
