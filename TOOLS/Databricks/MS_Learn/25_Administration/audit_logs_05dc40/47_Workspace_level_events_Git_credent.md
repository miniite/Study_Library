---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/47_Workspace_level_events_Git_credent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Git credential events

[← Workspace-level events - Git folder events](<46_Workspace_level_events_Git_folder.md>) · [Workspace-level events - Global init scripts events →](<48_Workspace_level_events_Global_init.md>) · section 47/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 47/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to Git credentials for [Databricks Git folders](<../../23_Developers/repos.md>).

These events are logged under the `service_name` of `gitCredentials`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `createGitCredential` | A user creates a git credential. | - `git_provider` - `git_username` |
| `deleteGitCredential` | A user deletes a git credential. | - `id` |
| `getGitCredential` | A user gets a git credentials. | - `id` |
| `linkGitProvider` | A user links a git provider. | - `git_provider` - `principal_id` |
| `listGitCredentials` | A user lists all git credentials. | - `principal_id` |
| `updateGitCredential` | A user updates a git credential. | - `id` - `git_provider` - `git_username` |
