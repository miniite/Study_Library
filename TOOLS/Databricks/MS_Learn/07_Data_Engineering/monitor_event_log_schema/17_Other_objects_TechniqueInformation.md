---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/17_Other_objects_TechniqueInformation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - TechniqueInformation object

[← Other objects - TaskSlotMetrics object](<16_Other_objects_TaskSlotMetrics_obje.md>) · [overview ↑](<_index.md>) · section 17/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 17/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Refresh methodology information for a planning event.

| Field | Description |
| --- | --- |
| `maintenance_type` | Maintenance type related to this piece of information. If the type is not `MAINTENANCE_TYPE_COMPLETE_RECOMPUTE` or `MAINTENANCE_TYPE_NO_OP`, the flow incrementally refreshed. For details, see [MaintenanceType object](#maintenancetype). |
| `is_chosen` | True for the technique that was chosen for the refresh. |
| `is_applicable` | Whether the maintenance type is applicable. |
| `incrementalization_issues` | Incrementalization issues that might cause an update to fully refresh. For details, see [IncrementalizationIssue object](#incrementalizationissue). |
| `change_set_information` | Information about the final produced change set. Values are one of:   - `CHANGE_SET_TYPE_APPEND_ONLY` - `CHANGE_SET_TYPE_GENERAL_ROW_CHANGE` |
