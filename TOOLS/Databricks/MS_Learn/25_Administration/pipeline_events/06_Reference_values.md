---
id: "TOOLS/Databricks/MS_Learn/25_Administration/pipeline_events/06_Reference_values"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline events system table reference - Reference values

[← Setting up alerts](<05_Setting_up_alerts.md>) · [overview ↑](<_index.md>) · section 6/6 of [Pipeline events system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Reference for the pipeline events system table for Lakeflow pipelines. Documents the schema, severity levels, common event types, and example queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Level values

| Value | Description |
| --- | --- |
| `INFO` | Normal pipeline activity (flow progress, update lifecycle transitions, configuration changes). |
| `WARN` | Non-fatal issues the pipeline recovered from, or that may require attention. |
| `ERROR` | Failures that prevented the pipeline from making progress on a flow or update. |
| `METRICS` | Quantitative measurements emitted during execution (row counts, throughput, latency). |

### Maturity level values

| Value | Description |
| --- | --- |
| `STABLE` | The event schema is stable. Breaking changes are not expected. Safe to build production queries and alerts on. |
| `EVOLVING` | The event schema may change in future releases. Use with care. |
| `DEPRECATED` | The event type or schema is deprecated and will be removed in future releases. Migrate off it. |

### Event type values

The `event_type` field is an enumeration. The full set of values:

| Value | Description |
| --- | --- |
| `create_update` | A new pipeline update was requested. |
| `update_progress` | A pipeline update transitioned through a lifecycle state. |
| `flow_progress` | A flow (dataset) within an update transitioned through a state. |
| `flow_definition` | Static metadata about a flow. |
| `dataset_definition` | Static metadata about a dataset. |
| `sink_definition` | Static metadata about an output sink. |
| `deprecation` | A deprecated feature was used by the pipeline. |
| `autoscale` | Cluster autoscaling decision. |
| `unsupported_operation` | An operation that is not supported in the current configuration. |
| `cluster_resources` | Task slot and autoscale metrics for the backing compute. |
| `planning_information` | Planning-phase information for the update. |
| `gc_pressure` | Garbage collection pressure on driver or executors. |
| `abnormal_termination` | The update terminated abnormally. |
| `disk_space` | Disk space pressure on the cluster. |
| `hook_progress` | Lifecycle progress of a pipeline hook. |
| `dataset_life_cycle` | A dataset lifecycle event. |
| `background_operation` | A background operation transitioned through a state. |
| `remote_api_usage` | The pipeline made an outbound API call. |
| `operation_progress` | Progress for a generic operation. |
| `stream_progress` | Progress for a streaming query backing a flow. |
| `rewind_summary` | Summary of a pipeline [rewind](<../../07_Data_Engineering/rewind/_index.md>) operation. |
| `advisory` | An advisory message from the engine. |
| `runtime_details` | Detailed runtime configuration. |
| `resource_info` | Resource information (cluster, instance type, etc.). |
| `file_notification_set_up` | File notification setup status (for cloud-files sources). |
| `behavior_change_in_spark_connect` | Behavior-change notification under Spark Connect. |
| `user_action` | A user-initiated action against the pipeline. |
| `user_code_context` | Context about the user code associated with the event. |
