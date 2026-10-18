---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/05_Workspace_level_events_Groups_even"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Groups events

[← Workspace-level events - IP access list events](<04_Workspace_level_events_IP_access_l.md>) · [Workspace-level events - IAM role events →](<06_Workspace_level_events_IAM_role_ev.md>) · section 5/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This service is unavailable through Azure diagnostic settings. Enable the [audit log system table](<../audit_logs.md>) to access these events.

These events are logged at the workspace level. This service includes events related to account and workspace groups. These actions are related to legacy ACL groups. For actions related to account- and workspace-level groups, see [Authentication events](#accounts) and [Account-level authentication events](#account-accounts).

These events are logged under the `service_name` of `groups`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `addPrincipalToGroup` | An admin adds a user to a group. | - `user_name` - `parent_name` |
| `createGroup` | An admin creates a group. | - `group_name` |
| `getGroupMembers` | An admin views group members. | - `group_name` |
| `getGroups` | An admin views a list of groups | none |
| `getInheritedGroups` | An admin views inherited groups | none |
| `removeGroup` | An admin removes a group. | - `group_name` |
