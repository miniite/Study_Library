---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/06_Workspace_level_events_IAM_role_ev"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - IAM role events

[← Workspace-level events - Groups events](<05_Workspace_level_events_Groups_even.md>) · [Workspace-level events - AI/BI dashboard events →](<07_Workspace_level_events_AI_BI_dashb.md>) · section 6/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following event is logged at the workspace level.

These events are logged under the `service_name` of `iamRole`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `changeIamRoleAcl` | A workspace admin changes permissions for an IAM role. | - `targetUserId` - `shardName` - `resourceId` - `aclPermissionSet` |
