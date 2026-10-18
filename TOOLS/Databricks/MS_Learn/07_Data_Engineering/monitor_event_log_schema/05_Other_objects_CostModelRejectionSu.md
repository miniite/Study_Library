---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/05_Other_objects_CostModelRejectionSu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - CostModelRejectionSubType object

[← Other objects - AutoscaleInfo object](<04_Other_objects_AutoscaleInfo_object.md>) · [Other objects - DataQualityMetrics object →](<06_Other_objects_DataQualityMetrics_o.md>) · section 5/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An enum of reasons that incrementalization is rejected, based on cost of full refresh versus incremental refresh in a `planning_information` event.

| Value | Description |
| --- | --- |
| `NUM_JOINS_THRESHOLD_EXCEEDED` | Fully refresh because the query contains too many joins. |
| `CHANGESET_SIZE_THRESHOLD_EXCEEDED` | Fully refresh because too many rows in the base tables changed. |
| `TABLE_SIZE_THRESHOLD_EXCEEDED` | Fully refresh because the base table size exceeded the threshold. |
| `EXCESSIVE_OPERATOR_NESTING` | Fully refresh because the query definition is complex and has many levels of operator nesting. |
| `COST_MODEL_REJECTION_SUB_TYPE_UNSPECIFIED` | Fully refresh for any other reason. |
