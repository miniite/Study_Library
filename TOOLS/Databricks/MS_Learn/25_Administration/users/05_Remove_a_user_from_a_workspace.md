---
id: "TOOLS/Databricks/MS_Learn/25_Administration/users/05_Remove_a_user_from_a_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage users - Remove a user from a workspace

[← Assign a user to a workspace](<04_Assign_a_user_to_a_workspace.md>) · [Deactivate a user →](<06_Deactivate_a_user.md>) · section 5/7 of [Manage users](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to manage users in Azure Databricks workspaces as an account admin or workspace admin. You can add, update, or remove users.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a user is removed from a workspace, the user can no longer access the workspace, however permissions are maintained on the user. If the user is later added back to the workspace, they regain their previous permissions.

### Account console

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **Workspaces**.
3. Click your workspace name.
4. On the **Permissions** tab, find the user.
5. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the far right of the user row and select **Remove**.
6. On the confirmation dialog, click **Remove**.

### Workspace admin settings

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Users**, click **Manage**.
5. Find the user and ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu at the far right of the user row and select **Remove**.
6. Click **Delete** to confirm.

## Assign the workspace admin role to a user

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Users**, click **Manage**.
5. Select the user.
6. Under **Entitlements**, turn on **Admin access**.

To remove the workspace admin role from a workspace user, perform the same steps, but clear the **Admin access** toggle.
