---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_groups/06_Assign_a_group_to_a_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage groups - Assign a group to a workspace

[← Change the name of a group](<05_Change_the_name_of_a_group.md>) · [Remove a group from a workspace →](<07_Remove_a_group_from_a_workspace.md>) · section 6/10 of [Manage groups](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn how admins create and manage Azure Databricks groups. Groups make it easier to assign access to workspaces, data, and other securable objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-groups); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins and workspace admins can assign groups to a Azure Databricks workspace using the account console or the workspace admin settings page.

### Account console

Workspace-local groups are not assignable to workspaces using the account console.

1. As an account admin, log in to the account console.
2. In the sidebar, click **Workspaces**.
3. Click your workspace name.
4. On the **Permissions** tab, click **Add permissions**.
5. Search for and select the group, assign workspace entitlements, and click **Save**.

### Workspace admin settings

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click the **Identity and access** tab.
4. Next to **Groups**, click **Manage**.
5. Click **Add Group**.
6. Select an existing group to assign to the workspace.
7. Select entitlements for the group.
8. Click **Add**.
