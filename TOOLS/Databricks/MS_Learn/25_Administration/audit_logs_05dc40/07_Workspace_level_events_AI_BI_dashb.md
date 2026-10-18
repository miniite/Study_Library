---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/07_Workspace_level_events_AI_BI_dashb"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - AI/BI dashboard events

[← Workspace-level events - IAM role events](<06_Workspace_level_events_IAM_role_ev.md>) · [Workspace-level events - Alerts events →](<08_Workspace_level_events_Alerts_even.md>) · section 7/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [AI/BI dashboards](<../../16_Business_intelligence/dashboards.md>).

These events are logged under the `service_name` of `dashboards`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `getDashboard` | A user accesses the draft version of a dashboard either by viewing it in the UI or requesting the dashboard definition using the API. Only workspace users can access the draft version of a dashboard. | - `dashboard_id` |
| `getPublishedDashboard` | A user accesses the published version of a dashboard by viewing in the UI or requesting the dashboard definition using the API. Includes activity from both workspace users and account users. Excludes receiving a PDF snapshot of a dashboard using scheduled email. | - `dashboard_id` - `credentials_embedded` |
| `executeQuery` | A user executes a query from a dashboard. | - `dashboard_id` - `statement_id` - `details` |
| `cancelQuery` | A user cancels a query from a dashboard. | - `dashboard_id` - `statement_id` |
| `getQueryResult` | A user receives the results of a query from a dashboard. | - `dashboard_id` - `statement_id` |
| `triggerDashboardSnapshot` | A user downloads a PDF snapshot of a dashboard. | - `dashboard_id` - `name` |
| `sendDashboardSnapshot` | A PDF snapshot of a dashboard is sent through a scheduled email or notification destination. The request parameters values depend on the type of recipient. For a Databricks notification destination, only the `destination_id` is shown. For a Databricks user, the subscriber's user ID and email address are shown. If the recipient is an email address, only the email address is shown. | - `dashboard_id` - `subscriber_destination_id` - `subscriber_user_details.user_id` - `subscriber_user_details.email_address` |
| `getDashboardDetails` | A user accesses details of a draft dashboard, such as datasets and widgets. `getDashboardDetails` is always emitted when a user views a draft dashboard using UI or requests the dashboard definition using the API. | - `dashboard_id` |
| `createDashboard` | A user creates a new AI/BI dashboard using the UI or API. | - `dashboard_id` |
| `updateDashboard` | A user makes an update to an AI/BI dashboard using the UI or API. | - `dashboard_id` |
| `cloneDashboard` | A user clones an AI/BI dashboard. | - `source_dashboard_id` - `new_dashboard_id` |
| `publishDashboard` | A user publishes an AI/BI dashboard with shared or individual data permissions using the UI or API. | - `dashboard_id` - `credentials_embedded` - `warehouse_id` |
| `unpublishDashboard` | A user unpublishes a published AI/BI dashboard using the UI or API. | - `dashboard_id` |
| `trashDashboard` | A user moves a dashboard to the trash using the dashboard UI or Lakeview API commands. This event is logged only when performed through these channels, not for workspace actions. To audit workspace actions, see [Workspace events](#workspace). | - `dashboard_id` |
| `restoreDashboard` | A user restores an AI/BI dashboard from the trash using the dashboard UI or Lakeview API commands. This event is logged only when performed through these channels, not for workspace actions. To audit workspace actions, see [Workspace events](#workspace). | - `dashboard_id` |
| `migrateDashboard` | A user migrates a DBSQL dashboard to an AI/BI dashboard. | - `source_dashboard_id` - `new_dashboard_id` - `update_parameter_syntax` |
| `createSchedule` | A user creates an email subscription schedule. | - `dashboard_id` - `schedule_id` - `schedule` |
| `updateSchedule` | A user makes an update to an AI/BI dashboard's schedule. | - `dashboard_id` - `schedule_id` |
| `deleteSchedule` | A user deletes an AI/BI dashboard's schedule. | - `dashboard_id` - `schedule_id` |
| `createSubscription` | A user subscribes an email destination to an AI/BI dashboard schedule. | - `dashboard_id` - `schedule_id` - `schedule` |
| `deleteSubscription` | A user deletes an email destination from an AI/BI dashboard schedule. | - `dashboard_id` - `schedule_id` |
