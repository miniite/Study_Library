---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_groups/03_Add_members_to_a_group"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage groups - Add members to a group

[← Add groups to your account](<02_Add_groups_to_your_account.md>) · [Create and manage the `databricks_pii_access` group →](<04_Create_and_manage_the_databricks_p.md>) · section 3/10 of [Manage groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Learn how admins create and manage Azure Databricks groups. Groups make it easier to assign access to workspaces, data, and other securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins and workspace admins can add groups to the Azure Databricks account using the account console or the workspace admin settings page. Group managers that are not workspace admins must manage group membership using the [Account Groups API](#manage-groups-api).

Note

To keep external groups in sync with Microsoft Entra ID, you cannot manage membership of external groups in the account console by default. To update external group membership from the Azure Databricks UI, an account admin can disable **Immutable external groups preview** in the account console preview page. External groups that are managed using automatic identity management cannot not be updated in Azure Databricks even when the immutable external groups preview is disabled.

### Account console

1. As an account admin, log in to the account console.
2. In the sidebar, click **User management**.
3. On the **Groups** tab, select the group you want to update.
4. Click **Add members**.
5. Search for the user, group, or service principal you want to add and select it.
6. Click **Add**.

There is a delay of a few minutes between updating a group and the group membership being fully propagated across all systems.

### Workspace admin settings

Note

You cannot add a child group to the `admins` group. You cannot add workspace-local groups or system groups as members of account groups.

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click the **Identity and access** tab.
4. Next to **Groups**, click **Manage**.
5. Select the group you want to update. You must have the Manage permission on the group to update it.
6. On the **Members** tab, click **Add members**.
7. In the dialog, browse or search for the users, service principals, and groups you want to add and select them.
8. Click **Confirm**.
