---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema

**Learn page, split into 17 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Databricks recommends querying pipeline events with the [`pipeline_events` system table](<../monitor_and_query_events.md>). See its [schema](<../../25_Administration/pipeline_events/_index.md>). The system table is in Beta.

The pipeline event log contains all information related to a pipeline, including audit logs, data quality checks, pipeline progress, and data lineage.

The following tables describe the event log schema. Some of these fields contain JSON data that require parsing to perform some queries, such as the `details` field. Azure Databricks supports the `:` operator to parse JSON fields. See [`:` (colon sign) operator](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/colonsign).

Note

Some fields in the event log are for internal use by Azure Databricks. The following documentation describes the fields that are intended for customer consumption.

For details about using the pipeline event log, see [Pipeline event log](<../monitor_event_logs/_index.md>).

## Sections (read in order)

1. [PipelineEvent object](<01_PipelineEvent_object.md>)
2. [The details object](<02_The_details_object.md>)
3. [Details types](<03_Details_types.md>)
4. [Other objects - AutoscaleInfo object](<04_Other_objects_AutoscaleInfo_object.md>)
5. [Other objects - CostModelRejectionSubType object](<05_Other_objects_CostModelRejectionSu.md>)
6. [Other objects - DataQualityMetrics object](<06_Other_objects_DataQualityMetrics_o.md>)
7. [Other objects - ExpectationMetrics object](<07_Other_objects_ExpectationMetrics_o.md>)
8. [Other objects - FlowMetrics object](<08_Other_objects_FlowMetrics_object.md>)
9. [Other objects - IncrementalizationIssue object](<09_Other_objects_IncrementalizationIs.md>)
10. [Other objects - IssueType object](<10_Other_objects_IssueType_object.md>)
11. [Other objects - MaintenanceType object](<11_Other_objects_MaintenanceType_obje.md>)
12. [Other objects - Origin object](<12_Other_objects_Origin_object.md>)
13. [Other objects - PlanNotDeterministicSubType object](<13_Other_objects_PlanNotDeterministic.md>)
14. [Other objects - PlanNotIncrementalizableSubType object](<14_Other_objects_PlanNotIncrementaliz.md>)
15. [Other objects - TableInformation object](<15_Other_objects_TableInformation_obj.md>)
16. [Other objects - TaskSlotMetrics object](<16_Other_objects_TaskSlotMetrics_obje.md>)
17. [Other objects - TechniqueInformation object](<17_Other_objects_TechniqueInformation.md>)
