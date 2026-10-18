---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/04_Workspace_level_events_IP_access_l"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - IP access list events

[← Workspace-level events - Token management events](<03_Workspace_level_events_Token_manag.md>) · [Workspace-level events - Groups events →](<05_Workspace_level_events_Groups_even.md>) · section 4/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are related to IP access lists.

These events are logged under the `service_name` of `accounts`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createIpAccessList` | An IP access list is added to the workspace. | - `ipAccessListId` - `userId` |
| `deleteIpAccessList` | An IP access list is deleted from the workspace. | - `ipAccessListId` - `userId` |
| `IpAccessDenied` | A user attempts to connect to the service through a denied IP. | - `path` - `user` - `userId` |
| `ipAccessListQuotaExceeded` |  | - `userId` |
| `updateIpAccessList` | An IP access list is changed. | - `ipAccessListId` - `userId` |
