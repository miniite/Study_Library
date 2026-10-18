---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/08_Workspace_level_events_Alerts_even"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Alerts events

[← Workspace-level events - AI/BI dashboard events](<07_Workspace_level_events_AI_BI_dashb.md>) · [Workspace-level events - Clusters events →](<09_Workspace_level_events_Clusters_ev.md>) · section 8/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

These events are logged at the workspace level. This service includes events related to [alerts](<../../09_Data_warehousing/alerts.md>).

Note

This service does not record legacy alert events. Legacy alert events are logged under the `databrickssql` service.

These events are logged under the `service_name` of `alerts`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `apiCreateAlert` | A user creates an alert using the Alerts V2 API. | - `alert.id` |
| `apiGetAlert` | A user gets an alert using the Alerts V2 API. | - `alert_id` |
| `apiTrashAlert` | A user deletes an alert using the Alerts V2 API. | - `alert_id` |
| `apiUpdateAlert` | A user updates an alert using the Alerts V2 API. | - `alert.id` |
| `cloneAlert` | A user clones an existing alert. | - `alert_id` |
| `createAlert` | A user creates a new alert. | - `alert_id` |
| `getAlert` | A user gets information about an alert using the UI. | - `alert_id` |
| `previewAlertEvaluate` | The **Test condition** feature returns the results of the alert test. | - `execution_session_id` |
| `previewAlertExecute` | A user uses the **Test condition** feature to preview and test their alert. | - `warehouse_id` |
| `runNowAlert` | A user clicks the **Run now** button to run the alert query immediately. | - `alert_id` |
| `updateAlert` | A user updates the details of an alert. | - `alert.id` |
