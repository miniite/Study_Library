---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/59_Workspace_level_events_Databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Databricks workspace access events

[← Workspace-level events - Partner Connect events](<58_Workspace_level_events_Partner_Con.md>) · [Account-level services - Account access control events →](<60_Account_level_services_Account_acc.md>) · section 59/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 59/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to remote workspace access by Databricks personnel. For more information, see [Workspace access for Azure Databricks personnel](<../workspace_access.md>).

These events are logged under the `service_name` of `genie`. The `genie` service name is a legacy identifier and is unrelated to the [`genieChat`](#genie-chat) or [`aibiGenie`](#ai-bi) services.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `databricksAccess` | A Databricks personnel is authorized to access a customer environment. | - `duration` - `approver` - `reason` - `authType` - `user` |
