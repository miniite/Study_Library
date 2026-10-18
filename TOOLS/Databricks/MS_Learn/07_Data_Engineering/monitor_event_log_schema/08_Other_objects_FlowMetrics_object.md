---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/08_Other_objects_FlowMetrics_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - FlowMetrics object

[← Other objects - ExpectationMetrics object](<07_Other_objects_ExpectationMetrics_o.md>) · [Other objects - IncrementalizationIssue object →](<09_Other_objects_IncrementalizationIs.md>) · section 8/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metrics about the flow, including both total for the flow, and broken out by specific source. Used in a `flow_progress` event details.

Each streaming source supports only specific flow metrics. The following table shows the metrics available for supported streaming sources:

| source | backlog bytes | backlog records | backlog seconds | backlog files |
| --- | --- | --- | --- | --- |
| Kafka | ✓ | ✓ |  |  |
| Kinesis | ✓ |  | ✓ |  |
| Delta | ✓ |  |  | ✓ |
| Auto Loader | ✓ |  |  | ✓ |
| Google Pub/Sub | ✓ | ✓ |  |  |

| Field | Description |
| --- | --- |
| `num_output_rows` | Number of output rows written by an update of this flow. |
| `backlog_bytes` | Total backlog as bytes across all input sources in the flow. |
| `backlog_records` | Total backlog records across all input sources in the flow. |
| `backlog_files` | Total backlog files across all input sources in the flow. |
| `backlog_seconds` | Maximum backlog seconds across all input sources in the flow. |
| `executor_time_ms` | Sum of all task execution times in milliseconds of this flow over the reporting period. |
| `executor_cpu_time_ms` | Sum of all task execution CPU times in milliseconds of this flow over the reporting period. |
| `num_upserted_rows` | Number of output rows upserted into the dataset by an update of this flow. |
| `num_deleted_rows` | Number of existing output rows deleted from the dataset by an update of this flow. |
| `num_output_bytes` | Number of output bytes written by an update of this flow. |
| `source_metrics` | Metrics for each input source in the flow. Useful for monitoring ingestion progress from sources outside Lakeflow pipelines (like Apache Kafka, Pulsar, or Auto Loader). Includes the fields:   - `source_name`: The name of the source. - `backlog_bytes`: Backlog as bytes for this source. - `backlog_records`: Backlog records for this source. - `backlog_files`: Backlog files for this source. - `backlog_seconds`: Backlog seconds for this source. |
