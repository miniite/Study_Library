---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/11_Other_objects_MaintenanceType_obje"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - MaintenanceType object

[← Other objects - IssueType object](<10_Other_objects_IssueType_object.md>) · [Other objects - Origin object →](<12_Other_objects_Origin_object.md>) · section 11/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An enum of maintenance types that might be chosen during a `planning_information` event. If the type is not `MAINTENANCE_TYPE_COMPLETE_RECOMPUTE` or `MAINTENANCE_TYPE_NO_OP`, the type is an incremental refresh.

| Value | Description |
| --- | --- |
| `MAINTENANCE_TYPE_COMPLETE_RECOMPUTE` | Full recompute; always shown. |
| `MAINTENANCE_TYPE_NO_OP` | When base tables do not change. |
| `MAINTENANCE_TYPE_PARTITION_OVERWRITE` | Incrementally refresh affected partitions when the materialized view is co-partitioned with one of the source tables. |
| `MAINTENANCE_TYPE_ROW_BASED` | Incrementally refresh by creating modular changesets for various operations, such as `JOIN`, `FILTER`, and `UNION ALL,` and composing them to calculate complex queries. Used when [Row tracking](<../../21_Tables/row_tracking.md>) for the source tables is enabled, and there is a limited number of joins for the query. |
| `MAINTENANCE_TYPE_APPEND_ONLY` | Incrementally refresh by only computing new rows because there were no upserts or deletes in the source tables. |
| `MAINTENANCE_TYPE_GROUP_AGGREGATE` | Incrementally refresh by calculating changes for each aggregate value. Used when associative aggregates, such as `count`, `sum`, `mean`, and `stddev`, are at the topmost level of the query. |
| `MAINTENANCE_TYPE_GENERIC_AGGREGATE` | Incrementally refresh by calculating only the affected aggregate groups. Used when aggregates like `median` (not just associative ones) are at the topmost level of the query. |
| `MAINTENANCE_TYPE_WINDOW_FUNCTION` | Incrementally refresh queries with window functions like `PARTITION BY` by recomputing only the changed partitions. Used when all of the window functions have a `PARTITION BY` or `JOIN` clause and are at the topmost level of the query. |
