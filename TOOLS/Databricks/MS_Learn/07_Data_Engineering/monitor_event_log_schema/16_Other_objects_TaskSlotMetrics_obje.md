---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/16_Other_objects_TaskSlotMetrics_obje"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - TaskSlotMetrics object

[← Other objects - TableInformation object](<15_Other_objects_TableInformation_obj.md>) · [Other objects - TechniqueInformation object →](<17_Other_objects_TechniqueInformation.md>) · section 16/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The task slot metrics for a cluster. Only applies to pipeline updates running on classic compute.

| Field | Description |
| --- | --- |
| `summary_duration_ms` | The duration in milliseconds over which aggregate metrics (for example, `avg_num_task_slots`) are calculated. |
| `num_task_slots` | The number of Spark task slots at the reporting instant. |
| `avg_num_task_slots` | The average number of Spark task slots over summary duration. |
| `avg_task_slot_utilization` | The average task slot utilization (number of active tasks divided by number of task slots) over summary duration. |
| `num_executors` | The number of Spark executors at the reporting instant. |
| `avg_num_queued_tasks` | The average task queue size (number of total tasks minus number of active tasks) over summary duration. |
