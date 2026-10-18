---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/24_Workspace_level_events_Data_monito"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Data monitoring events

[← Workspace-level events - Data classification events](<23_Workspace_level_events_Data_classi.md>) · [Workspace-level events - Request for access events →](<25_Workspace_level_events_Request_for.md>) · section 24/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 24/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Data Quality Monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>).

These events are logged under the `service_name` of `dataMonitoring`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `CancelRefresh` | User cancels a monitor refresh. | - `full_table_name_arg` - `refresh_id` |
| `CreateMonitor` | User creates a monitor. | - `data_classification_config` - `full_table_name_arg` - `assets_dir` - `schedule` - `output_schema_name` - `notifications` - `inference_log` - `custom_metrics` - `slicing_exprs` - `snapshot` - `time_series` |
| `DeleteMonitor` | User deletes a monitor. | - `full_table_name_arg` |
| `RegenerateDashboard` | User regenerates a monitor dashboard. | - `full_table_name_arg` |
| `RunRefresh` | Monitor is refreshed, either by schedule or manually. | - `full_table_name_arg` |
| `UpdateMonitor` | User makes an update to a monitor. | - `data_classification_config` - `table_name` - `full_table_name_arg` - `drift_metrics_table_name` - `dashboard_id` - `custom_metrics` - `assets_dir` - `monitor_version` - `profile_metrics_table_name` - `baseline_table_name` - `status` - `output_schema_name` - `inference_log` - `slicing_exprs` - `latest_monitor_failure_msg` - `notifications` - `schedule` - `snapshot` |
