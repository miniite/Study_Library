---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/58_Workspace_level_events_Partner_Con"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Partner Connect events

[← Workspace-level events - Webhook events](<57_Workspace_level_events_Webhook_eve.md>) · [Workspace-level events - Databricks workspace access events →](<59_Workspace_level_events_Databricks.md>) · section 58/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 58/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Partner Connect](<../../24_Technology_partners/partner_connect.md>).

These events are logged under the `service_name` of `partnerHub`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createOrReusePartnerConnection` | A workspace admin sets up a connection to a partner solution. | - `partner_name` |
| `deletePartnerConnection` | A workspace admin deletes a partner connection. | - `partner_name` |
| `downloadPartnerConnectionFile` | A workspace admin downloads the partner connection file. | - `partner_name` |
| `setupResourcesForPartnerConnection` | A workspace admin sets up resources for a partner connection. | - `partner_name` |
