---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_logs/11_Audit_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log - Audit pipelines

[← Advanced queries - Monitor pipeline streaming metrics](<10_Advanced_queries_Monitor_pipeline.md>) · [Query user actions in the event log →](<12_Query_user_actions_in_the_event_lo.md>) · section 11/12 of [Pipeline event log](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - Query the Lakeflow pipeline event log, a Delta table in Unity Catalog, to monitor updates, data quality, lineage, costs, autoscaling, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use event log records and other Azure Databricks audit logs to get a complete picture of how data is being updated in a pipeline.

A pipeline runs updates with its owner's credentials. You can change the credentials used by [changing the pipeline owner](<../privileges.md#change-owner>). The audit log records the user for actions on the pipeline, including pipeline creation, edits to configuration, and triggering updates.

See [Unity Catalog events](<../../25_Administration/audit_logs_05dc40/_index.md>) for a reference of Unity Catalog audit events.
