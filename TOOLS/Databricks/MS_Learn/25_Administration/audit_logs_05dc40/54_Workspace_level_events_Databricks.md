---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/54_Workspace_level_events_Databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Databricks Apps events

[← Workspace-level events - Web terminal events](<53_Workspace_level_events_Web_termina.md>) · [Workspace-level events - Marketplace consumer events →](<55_Workspace_level_events_Marketplace.md>) · section 54/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 54/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Databricks Apps](<../../19_Apps/databricks_apps.md>).

These events are logged under the `service_name` of `apps`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createApp` | A user creates a custom app using the Apps UI or API. | - `app` |
| `installTemplateApp` | A user installs a template app using the Apps UI or API. | - `app` |
| `updateApp` | A user updates an app using the Apps UI or API. | - `app` |
| `startApp` | A user starts the app compute using the Apps UI or API. | - `name` |
| `stopApp` | A user stops the app compute using the Apps UI or API. | - `name` |
| `deployApp` | A user deploys an app using the Apps UI or API. | - `app_deployment` |
| `deleteApp` | A user deletes an app using the Apps UI or API. | - `name` |
| `changeAppsAcl` | A user updates an app's access using the Apps UI or API. | - `request_object_type` - `request_object_id` - `access_control_list` |
