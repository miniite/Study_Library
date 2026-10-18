---
id: "TOOLS/Databricks/MS_Learn/25_Administration/groups"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/groups"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Groups

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/groups)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how admins create and manage Azure Databricks groups. Groups make it easier to assign access to workspaces, data, and other securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/groups](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page gives an overview of groups in Azure Databricks. For how to manage groups, see [Manage groups](<manage_groups/_index.md>).

Groups simplify identity management by making it easier to assign access to workspaces, data, and other securable objects. All Databricks identities can be assigned as members of groups.

Groups can also function as roles. You can grant users, service principals, or other groups the **Assume** permission on a group, which lets them assume it as a role, replacing their user-identity permissions with the role's permissions for the duration of the session. Users assume a role through the role switcher, dedicated access mode clusters assigned to a group, the CLI, the API, or third-party BI tools. See [Role-based access control (RBAC)](<../26_Security_compliance/rbac.md>).

Note

This page assumes your workspace has identity federation enabled, which is the default for most workspaces. For information about legacy workspaces without identity federation, see [Legacy workspaces without identity federation](<users_groups/_index.md>).

## Group sources

Azure Databricks groups are classified into four categories based on their source, which is shown in the **Source** column of the groups list

![Groups list in admin settings page.](<../_media/groups_b302ec_7bd10a.png>)

| Source | Description |
| --- | --- |
| **Account** | Can be granted access to data in a Unity Catalog metastore, assigned roles on service principals and groups, and permissions to workspaces, and permissions to workspace objects. Members inherit workspace object permissions from all account groups of which they are a member, regardless of whether the group is assigned to the workspace. These are the primary groups for managing access across the Azure Databricks account. |
| **External** | Created in Azure Databricks from your identity provider. These groups stay in sync with your IdP (such as Microsoft Entra ID). External groups are also considered account groups. |
| **System** | Created and maintained by Azure Databricks. Each account includes an `account users` group containing all users and service principals. Each workspace has two system groups: `users` (all principals granted access to the workspace) and `admins` (workspace administrators). System groups cannot be deleted or have their entitlement grants modified. |
| **Workspace** | Known as workspace-local groups, these are legacy groups that used only within the workspace in which they were created. They cannot be assigned to other workspaces, granted access to Unity Catalog data, or assigned account-level roles. Databricks recommends converting workspace-local groups to account groups for broader functionality. |

Note

Starting **June 15, 2026**, Databricks is rolling out a new behavior in which workspace entitlements are granted explicitly when principals are added to a workspace, and workspace system groups (`users` and `admins`) no longer carry assignable entitlements. The `users` group will have no entitlements, and the `admins` group will have all workspace entitlements. Both groups' entitlements are locked. Existing entitlements on `users` are automatically migrated to a workspace-local clone group so principals retain their access. The new behavior is auto-enabled on **July 27, 2026** for workspaces that haven't opted in or out, and enforced for all workspaces on **September 14, 2026**. For more information, see [Upcoming behavior change: Choose entitlements when adding principals to workspaces](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#system-groups-entitlements).

When automatic identity management is enabled, groups from your identity provider are visible in the account console and on the workspace admin settings page. Their status reflects their activity and state between your identity provider and Azure Databricks. See [User, service principal, and group statuses](<automatic_identity_management/_index.md>).

## Who can manage groups?

To create groups in Azure Databricks, you must be either:

- An account admin
- A workspace admin

To manage groups in Azure Databricks, you must have the **Manage** permission (Public Preview) on a group. This permission allows you to:

- Manage group membership
- Delete groups
- Assign the Manage and Assume permissions on the group to other users

By default:

- Account admins automatically have the Manage permission on all groups.
- Workspace admins automatically have the Manage permission on groups that they create.

The Manage permission can be configured by:

- Account admins, using the account console
- Workspace admins, using the workspace admin settings page
- Non-admin group managers, using the Accounts Access Control API

Workspace admins can also create and manage legacy [workspace-local groups](<workspace_local_groups.md>).

## Sync groups to your Azure Databricks account from Microsoft Entra ID

Databricks recommends syncing groups from Microsoft Entra ID to your Azure Databricks account.

You can sync groups from your Microsoft Entra ID automatically or using a SCIM provisioning connector.

**Automatic identity management** enables you to add users, service principals, and groups from Microsoft Entra ID into Azure Databricks without configuring an application in Microsoft Entra ID. Databricks uses Microsoft Entra ID as the source of record, so any changes to users or group memberships are respected in Azure Databricks. Automatic identity management supports nested groups. Automatic identity management is enabled by default for accounts created after August 1, 2025. For details, see [Automatic identity management](<automatic_identity_management/_index.md>).

**SCIM provisioning** enables you to configure an enterprise application in Microsoft Entra ID to keep users and groups in sync with Microsoft Entra ID. SCIM provisioning does not support nested groups. For instructions, see [Sync users and groups from Microsoft Entra ID using SCIM](<scim.md>).
