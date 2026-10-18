---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/49_Workspace_level_events_Remote_hist"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Remote history service events

[← Workspace-level events - Global init scripts events](<48_Workspace_level_events_Global_init.md>) · [Workspace-level events - Workspace events →](<50_Workspace_level_events_Workspace_e.md>) · section 49/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 49/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The Remote History Service is related to a [legacy notebook Git version control feature](https://learn.microsoft.com/en-us/azure/databricks/archive/repos/git-version-control-legacy). For events related to Git in [Databricks Git folders](<../../23_Developers/repos.md>), see [Git credential events](#git-credentials).

These events are logged at the workspace level. This service includes events related to adding and removing GitHub Credentials.

These events are logged under the `service_name` of `RemoteHistoryService`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `addUserGitHubCredentials` | User adds Github Credentials | none |
| `deleteUserGitHubCredentials` | User removes Github Credentials | none |
| `updateUserGitHubCredentials` | User updates Github Credentials | none |
