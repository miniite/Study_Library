---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/30_Workspace_level_events_Lakehouse_R"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Lakehouse Replay events

[← Workspace-level events - Predictive optimization events](<29_Workspace_level_events_Predictive.md>) · [Workspace-level events - DBFS events →](<31_Workspace_level_events_DBFS_events.md>) · section 30/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 30/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Lakehouse Replay](<../../18_Compute/lakehouse_replay.md>).

These events are logged under the `service_name` of `lakehouseReplay`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `replayResult` | Recorded each time Lakehouse Replay records the outcome of a replayed workload on a shadow cluster. | - `replay_id` - `statement_id` - `replay_timestamp` - `executed_by_user_id` - `bytes_scanned` |
