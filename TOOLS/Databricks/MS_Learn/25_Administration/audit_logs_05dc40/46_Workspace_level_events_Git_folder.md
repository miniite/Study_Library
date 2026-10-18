---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/46_Workspace_level_events_Git_folder"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Git folder events

[← Workspace-level events - Notebook events](<45_Workspace_level_events_Notebook_ev.md>) · [Workspace-level events - Git credential events →](<47_Workspace_level_events_Git_credent.md>) · section 46/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 46/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to [Databricks Git folders](<../../23_Developers/repos.md>). See also `gitCredentials`.

These events are logged under the `service_name` of `repos`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `checkoutBranch` | A user checks out a branch on the repo. | - `id` - `branch` |
| `commitAndPush` | A user commits and pushes to a repo. | - `id` - `message` - `files` - `checkSensitiveToken` |
| `createRepo` | A user creates a repo in the workspace. | - `url` - `provider` - `path` |
| `deleteRepo` | A user deletes a repo. | - `id` |
| `discard` | A user discards a commit to a repo. | - `id` - `file_paths` |
| `getRepo` | A user makes a call to get information about a single repo. | - `id` |
| `listRepos` | A user makes a call to get all repos they have Manage permissions on. | - `path_prefix` - `next_page_token` |
| `pull` | A user pulls the latest commits from a repo. | - `id` |
| `updateRepo` | A user updates the repo to a different branch or tag, or to the latest commit on the same branch. | - `id` - `branch` - `tag` - `git_url` - `git_provider` |
