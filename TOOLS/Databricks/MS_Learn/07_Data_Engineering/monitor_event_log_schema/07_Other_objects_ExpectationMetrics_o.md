---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/07_Other_objects_ExpectationMetrics_o"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - ExpectationMetrics object

[← Other objects - DataQualityMetrics object](<06_Other_objects_DataQualityMetrics_o.md>) · [Other objects - FlowMetrics object →](<08_Other_objects_FlowMetrics_object.md>) · section 7/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Metrics about expectations, for a specific expectation.

| Field | Description |
| --- | --- |
| `name` | The name of the expectation. |
| `dataset` | The name of the dataset to which the expectation was added. |
| `passed_records` | The number of records that pass the expectation. |
| `failed_records` | The number of records that fail the expectation. Tracks whether the expectation was met, but does not describe what happens to the records (warn, fail, or drop the records). |
