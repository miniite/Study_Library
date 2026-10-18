---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_groups/07_Remove_a_group_from_a_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage groups - Remove a group from a workspace

[← Assign a group to a workspace](<06_Assign_a_group_to_a_workspace.md>) · [Manage permissions on a group →](<08_Manage_permissions_on_a_group.md>) · section 7/10 of [Manage groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Learn how admins create and manage Azure Databricks groups. Groups make it easier to assign access to workspaces, data, and other securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When an account group is removed from a workspace, group members can no longer access the workspace, however permissions are maintained on the group. If the group is later added back to a workspace, the group regains its previous permissions.

Note

In an upcoming release, account group membership also affects workspace object permissions. Members inherit permissions on workspace objects, such as jobs, notebooks, and folders, from all account groups of which they are a member, regardless of whether those groups are assigned to the workspace. Use the [Orphaned permissions analysis notebook](https://docs.databricks.com/auth/orphaned-permissions-analysis.html) to review permission grants in your workspaces. See [Workspace object permissions will soon be inherited from all account groups](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#workspace-permission-inheritance).

Account admins and workspace admins can remove a group from a Azure Databricks workspace using the account console or the workspace admin settings page.

### Account console

Workspace-local groups cannot be removed from workspaces using the account console.

1. As an account admin, log in to the account console.
2. In the sidebar, click **Workspaces**.
3. Click your workspace name.
4. On the **Permissions** tab, find the group.
5. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the far right of the group row and select **Remove**.
6. In the confirmation dialog, click **Remove**.

### Workspace admin settings

Note

You cannot remove groups that are indirectly assigned to the workspace through membership in another group. To remove these groups, you must either remove them from their parent group or remove them at the account level.

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click the **Identity and access** tab.
4. Next to **Groups**, click **Manage**.
5. Select the group and click **x Delete**
6. Click **Delete** to confirm.
