---
id: "TOOLS/Databricks/MS_Learn/25_Administration/users/04_Assign_a_user_to_a_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage users - Assign a user to a workspace

[← Add users to your account](<03_Add_users_to_your_account.md>) · [Remove a user from a workspace →](<05_Remove_a_user_from_a_workspace.md>) · section 4/7 of [Manage users](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to manage users in Azure Databricks workspaces as an account admin or workspace admin. You can add, update, or remove users.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins and workspace admins can assign service principals to a Azure Databricks workspace using the account console or the workspace admin settings page.

### Account console

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **Workspaces**.
3. Click your workspace name.
4. On the **Permissions** tab, click **Add permissions**.
5. Search for and select the user, assign workspace entitlements, and click **Save**.

### Workspace admin settings

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Users**, click **Manage**.
5. Click **Add User**.
6. Select an existing user to assign to the workspace or click **Add new** to create a new user.
7. Select entitlements for the user.
8. Click **Add**.
