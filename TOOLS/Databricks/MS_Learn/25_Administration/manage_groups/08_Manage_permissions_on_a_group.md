---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_groups/08_Manage_permissions_on_a_group"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage groups - Manage permissions on a group

[← Remove a group from a workspace](<07_Remove_a_group_from_a_workspace.md>) · [Remove groups from your Azure Databricks account →](<09_Remove_groups_from_your_Azure_Data.md>) · section 8/10 of [Manage groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn how admins create and manage Azure Databricks groups. Groups make it easier to assign access to workspaces, data, and other securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Account admins can grant permissions on groups in the account console, and workspace admins can manage group permissions using the workspace admin settings page. Group managers that are not workspace admins can manage group permissions using the [Account Access Control API](https://docs.databricks.com/api/account/accountaccesscontrol).

You can grant the following permissions on a group:

- **Assume**: Lets users, service principals, or other groups assume a role. In Azure Databricks, a role is implemented as a group, and Assume is granted on a group. This is the foundation for role-based access control (RBAC). For more information, see [Role-based access control (RBAC)](<../../26_Security_compliance/rbac.md>).
- **Manage**: Lets users, service principals, or other groups manage group membership, delete groups, and assign the Manage and Assume permissions on the group to other principals.

### Account console

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **User management**.
3. On the **Groups** tab, find and click the group name.
4. Click the **Permissions** tab.
5. Click **Grant access**.
6. Search for and select the user, service principal, or group and select a permission.
7. Click **Save**.

### Workspace admin settings

You cannot assign workspace-local groups or system groups roles on account groups.

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click the **Identity and access** tab.
4. Next to **Groups**, click **Manage**.
5. Select the group you want to update. You must have the Manage permission on the group to update it.
6. Click the **Permissions** tab.
7. Click **Grant access**.
8. Search for and select the user, service principal, or group and select a permission.
9. Click **Save**.

## Assign account admin roles to a group

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **User management**.
3. On the **Groups** tab, find and click the group name.
4. Click the **Roles** tab.
5. Select **Account admin**.

You cannot assign the Billing admin or Marketplace admin roles to groups using the account console. To assign these roles to groups, use the [Account Access Control API](https://docs.databricks.com/api/account/accountaccesscontrol/updateruleset) with the following role identifiers:

- `roles/billing.admin` for Billing admin
- `roles/marketplace.admin` for Marketplace admin

## View parent groups

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Groups**, click **Manage**.
5. Select the group you want to view.
6. On the **Parent group** tab, view the parent groups for your group.
