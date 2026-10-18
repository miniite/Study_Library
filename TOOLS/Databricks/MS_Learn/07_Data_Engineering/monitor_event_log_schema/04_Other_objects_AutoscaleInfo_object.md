---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/04_Other_objects_AutoscaleInfo_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - AutoscaleInfo object

[← Details types](<03_Details_types.md>) · [Other objects - CostModelRejectionSubType object →](<05_Other_objects_CostModelRejectionSu.md>) · section 4/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The autoscale metrics for a cluster. Only applicable for pipelines running on classic compute.

| Field | Description |
| --- | --- |
| `state` | The Autoscaling status. Can be one of:   - `SUCCEEDED` - `RESIZING` - `FAILED` - `PARTIALLY_SUCCEEDED` |
| `optimal_num_executors` | The optimal number of executors. This is the optimal size suggested by the algorithm before being truncated by the user-specified min/max number of executors. |
| `latest_requested_num_executors` | The number of executors requested from the cluster manager by the state manager in the latest request. This is the number of executors the state manager is trying to scale to, and is updated when the state manager attempts to exit the scaling state in the event of timeouts. This field is not populated if there is no pending request. |
| `request_pending_seconds` | The length of time the scaling request has been pending. This is not populated if there is no pending request. |
