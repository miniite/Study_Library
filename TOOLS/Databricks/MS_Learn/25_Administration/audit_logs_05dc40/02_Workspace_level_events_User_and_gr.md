---
id: "TOOLS/Databricks/MS_Learn/25_Administration/audit_logs_05dc40/02_Workspace_level_events_User_and_gr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnostic log reference - Workspace-level events - User and group management events

[← Workspace-level events - Authentication events](<01_Workspace_level_events_Authenticat.md>) · [Workspace-level events - Token management events →](<03_Workspace_level_events_Token_manag.md>) · section 2/81 of [Diagnostic log reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/81)** - Reference for the Azure Databricks audit log services and events, listing what each event records so you can monitor account and workspace usage patterns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/audit-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These events are related to user and group management.

These events are logged under the `service_name` of `accounts`.

| action\_name | Description | request\_params |
| --- | --- | --- |
| `activateUser` | A user is reactivated after being deactivated. See [Deactivate users in workspace](<../users/_index.md>). | - `targetUserName` - `endpoint` - `targetUserId` |
| `add` | A user is added to a Azure Databricks workspace. | - `targetUserName` - `endpoint` - `targetUserId` |
| `addPrincipalToGroup` | A user is added to a workspace-level group. | - `targetGroupId` - `endpoint` - `targetUserId` - `targetGroupName` - `groupMembershipType` - `targetUserName` |
| `addPrincipalsToGroup` | Multiple users are added to a workspace-level group. | - `targetGroupId` - `endpoint` - `targetUserId` - `targetGroupName` - `groupMembershipType` - `targetUserName` |
| `changeDatabricksSqlAcl` | A user's Databricks SQL permissions are changed. | - `shardName` - `targetUserId` - `resourceId` - `aclPermissionSet` |
| `changeDatabricksWorkspaceAcl` | Permissions to a workspace are changed. | - `shardName` - `targetUserId` - `resourceId` - `aclPermissionSet` |
| `changeDatabricksWorkspaceDirectoryAcl` | Permissions to a workspace directory are changed. | - `shardName` - `targetUserId` - `resourceId` - `aclPermissionSet` |
| `changePassword` | A user's password is changed. | - `newPasswordSource` - `targetUserId` - `serviceSource` - `wasPasswordChanged` - `userId` |
| `changePasswordAcl` | Password changing permissions are changed in the account. | - `shardName` - `targetUserId` - `resourceId` - `aclPermissionSet` |
| `changeServicePrincipalAcls` | When a service principal's permissions are changed. | - `shardName` - `targetServicePrincipal` - `resourceId` - `aclPermissionSet` |
| `createGroup` | A workspace-level group is created. | - `endpoint` - `targetUserId` - `targetUserName` |
| `deactivateUser` | A user is deactivated in the workspace. See [Deactivate users in workspace](<../users/_index.md>). | - `targetUserName` - `endpoint` - `targetUserId` |
| `delete` | A user is deleted from the Azure Databricks workspace. | - `targetUserId` - `targetUserName` - `endpoint` |
| `deleteUser` | A user's personally identifiable information is purged after they have not belonged to any running workspaces for at least 7 days. |  |
| `disableClusterAcls` | Cluster access control is disabled for the workspace. | - `shardName` - `endpoint` |
| `disableTableAcls` | Table access control is disabled for the workspace. | - `shardName` - `endpoint` |
| `disableWorkspaceAcls` | Workspace access control is disabled for the workspace. | - `shardName` - `endpoint` |
| `enableClusterAcls` | Cluster access control is enabled for the workspace. | - `shardName` - `endpoint` |
| `enableTableAcls` | Table access control is enabled for the workspace. | - `shardName` - `endpoint` |
| `enableWorkspaceAcls` | Workspace access control is enabled for the workspace. | - `shardName` - `endpoint` |
| `removeAdmin` | A user is revoked of workspace admin permissions. | - `targetUserName` - `endpoint` - `targetUserId` |
| `removeGroup` | A group is removed from the workspace. | - `targetGroupId` - `targetGroupName` - `endpoint` |
| `removePrincipalFromGroup` | A user is removed from a group. | - `targetGroupId` - `endpoint` - `targetUserId` - `targetGroupName` - `groupMembershipType` - `targetUserName` |
| `removePrincipalsFromGroup` | Multiple users are removed from a workspace-level group. | - `targetGroupId` - `endpoint` - `targetUserId` - `targetGroupName` - `groupMembershipType` - `targetUserName` |
| `resetPassword` | A user's password is reset. | - `serviceSource` - `userId` - `endpoint` - `targetUserId` - `targetUserName` - `wasPasswordChanged` - `newPasswordSource` |
| `setAdmin` | A user is granted account admin permissions. | - `endpoint` - `targetUserName` - `targetUserId` |
| `updateGroup` | A group's properties are updated. | - `endpoint` - `targetGroupId` - `targetGroupName` |
| `updateUser` | A change is made to a user's account. | - `endpoint` - `targetUserName` - `targetUserId` - `targetUserExternalId` |
| `usernameDomainDenied` | A user sign-up attempt is denied because the email domain is not allowed. | - `targetUserName` |
| `validateEmail` | When a user validates their email after account creation. | - `endpoint` - `targetUserName` - `targetUserId` |
