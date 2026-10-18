---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/50_Workspace_level_events_Workspace_e"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - Workspace events

[← Workspace-level events - Remote history service events](<49_Workspace_level_events_Remote_hist.md>) · [Workspace-level events - Secrets events →](<51_Workspace_level_events_Secrets_eve.md>) · section 50/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 50/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are logged at the workspace level. This service includes events related to workspace management.

These events are logged under the `service_name` of `workspace`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `addPermissionAssignment` | An account admin adds a principal to a workspace. | - `principal_id` - `account_id` - `workspace_id` |
| `changeWorkspaceAcl` | Permissions to the workspace are changed. | - `shardName` - `targetUserId` - `aclPermissionSet` - `resourceId` |
| `createWorkspaceNode` | A user creates a workspace node, such as a folder, repository, or dashboard. | - `path` |
| `deletePermissionAssignment` | A workspace admin removes a principal from a workspace. | - `principal_id` - `account_id` - `workspace_id` |
| `deleteSetting` | A setting is deleted from the workspace. | - `settingKeyTypeName` - `settingKeyName` - `settingTypeName` - `settingName` |
| `fileCreate` | User creates a file in the workspace. | - `path` |
| `fileDelete` | User deletes a file in the workspace. | - `path` |
| `fileEditorOpenEvent` | User opens the file editor. | - `notebookId` - `path` |
| `getPermissionAssignment` | An account admin gets a workspace's permission assignments. | - `account_id` - `workspace_id` |
| `getRoleAssignment` | User gets a workspace's user roles. | - `account_id` - `workspace_id` |
| `mintOAuthAuthorizationCode` | Recorded when in-house OAuth authorization code is minted at the workspace level. | - `client_id` |
| `mintOAuthToken` | OAuth token is minted for workspace. | - `grant_type` - `scope` - `expires_in` - `client_id` |
| `moveWorkspaceNode` | A workspace admin moves workspace node. | - `destinationPath` - `path` |
| `purgeWorkspaceNodes` | A workspace admin purges workspace nodes. | - `treestoreId` |
| `reattachHomeFolder` | An existing home folder is re-attached for a user that is re-added to the workspace. | - `path` |
| `renameWorkspaceNode` | A workspace admin renames workspace nodes. | - `path` - `destinationPath` |
| `unmarkHomeFolder` | Home folder special attributes are removed when a user is removed from the workspace. | - `path` |
| `updateRoleAssignment` | A workspace admin updates a workspace user's role. | - `account_id` - `workspace_id` - `principal_id` - `role` |
| `updatePermissionAssignment` | A workspace admin adds a principal to the workspace. | - `principal_id` - `permissions` |
| `setSetting` | A workspace admin configures a workspace setting. | - `settingKeyTypeName` - `settingKeyName` - `settingTypeName` - `settingName` - `settingValueForAudit` |
| `workspaceConfEdit` | Workspace admin makes updates to a setting, for example enabling verbose audit logs. | - `workspaceConfKeys` - `workspaceConfValues` |
| `workspaceExport` | User exports a notebook from a workspace. | - `workspaceExportDirectDownload` - `workspaceExportFormat` - `notebookFullPath` |
| `workspaceInHouseOAuthClientAuthentication` | OAuth client is authenticated in workspace service. | - `user` |
