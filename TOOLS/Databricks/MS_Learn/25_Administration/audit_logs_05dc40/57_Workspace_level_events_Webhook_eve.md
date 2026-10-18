---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/57_Workspace_level_events_Webhook_eve"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Webhook events

[← Workspace-level events - Marketplace provider events](<56_Workspace_level_events_Marketplace.md>) · [Workspace-level events - Partner Connect events →](<58_Workspace_level_events_Partner_Con.md>) · section 57/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 57/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [notification destinations](<../notification_destinations/_index.md>).

These events are logged under the `service_name` of `webhookNotifications`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createWebhookApi` | A notification destination is created through the REST API, SDK, or Terraform. | - `display_name` - `config` |
| `deleteWebhookApi` | A notification destination is deleted through the REST API, SDK, or Terraform. | - `id` |
| `getWebhookApi` | A notification destination is read through the REST API, SDK, or Terraform. | - `id` |
| `testWebhook` | A test payload is sent to a destination to verify it can receive notifications. Recorded for both the Settings UI and the API. | - `id` |
| `updateWebhookApi` | A notification destination is updated through the REST API, SDK, or Terraform. | - `id` - `config` |
