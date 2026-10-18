---
id: "TOOLS/Databricks/MS_Learn/25_Administration/users/03_Add_users_to_your_account"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage users - Add users to your account

[← Sync users to your Azure Databricks account from your Microsoft Entra ID tenant](<02_Sync_users_to_your_Azure_Databrick.md>) · [Assign a user to a workspace →](<04_Assign_a_user_to_a_workspace.md>) · section 3/7 of [Manage users](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to manage users in Azure Databricks workspaces as an account admin or workspace admin. You can add, update, or remove users.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

A newly added user might take a short time to appear in search results on the workspace admin **Users** page. The delay affects search visibility only. It does not affect the user's access, and they appear in the full user list right away.

### Account console

Account admins can add users to your Azure Databricks account using the [account console](https://accounts.azuredatabricks.net). Users in a Azure Databricks account do not have any default access to a workspace, data, or compute resources. A user cannot belong to more than 50 Azure Databricks accounts.

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **User management**.
3. On the **Users** tab, click **Add User**.
4. Enter a name and email address for the user.
5. Click **Add user**.

### Workspace admin settings

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar of the Azure Databricks workspace and select **Settings**.
3. Click on the **Identity and access** tab.
4. Next to **Users**, click **Manage**.
5. Click **Add user**.
6. Click **Add new**.
7. Enter an email address for the user.

   You can add any user who belongs to the Microsoft Entra ID tenant of your Azure Databricks workspace. Adding a new user to your workspace also adds the user to your Azure Databricks account.
8. Click **Add**.

## Assign account admin roles to a user

Note

The **User** details page only displays roles that are directly assigned to the user. Roles inherited through group membership are active but their toggles are not shown as enabled in the UI.

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. In the sidebar, click **User management**.
3. Find and click the username.
4. On the **Roles** tab, select one or more roles.
