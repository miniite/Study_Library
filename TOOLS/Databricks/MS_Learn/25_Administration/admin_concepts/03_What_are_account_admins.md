---
id: "TOOLS/Databricks/MS_Learn/25_Administration/admin_concepts/03_What_are_account_admins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks administration overview - What are account admins?

[← Databricks admin types](<02_Databricks_admin_types.md>) · [Account admin responsibilities →](<04_Account_admin_responsibilities.md>) · section 3/6 of [Databricks administration overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Core concepts and foundational information about Databricks administration privileges, responsibilities, and admin types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts](https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins have privileges over the entire Azure Databricks account. As an account admin, you can manage account settings, set up user provisioning, create metastores for Unity Catalog enablement, and manage identities across all workspaces in the account.

Account admins can also delegate the account admin and workspace admin roles to any other user.

### Establish your first account admin

Note

The account console is not available in Azure Government regions.

For security and organizational integrity, Databricks requires that a Microsoft Entra ID Global Administrator establish your account's first account admin role. This ensures that a highly privileged service-specific admin role is not created without oversight from a higher-privileged admin.

Important

Your Microsoft Entra ID tenant must have at least one Azure Databricks workspace before you complete these steps. Creating the first workspace in the tenant creates your Azure Databricks account. If no workspace exists, signing in to the account console fails with the error `There was an unexpected error connecting to Databricks`. To create a workspace, see [Deploy a workspace using the Azure Portal](<../create_workspace.md>).

The Global Administrator should use the following instructions:

1. Sign into your Azure Portal with your Global Admin credentials.
2. Go to [accounts.azuredatabricks.net](https://accounts.azuredatabricks.net) and sign in with Microsoft Entra ID. Azure Databricks automatically creates an account admin role for you.
3. Click **User management**.
4. Find and click the username of the user you want to delegate the account admin role to.
5. On the **Roles** tab, turn on **Account admin**.

Once another user has the account admin role, the Microsoft Entra ID Global Administrator no longer needs to be involved. The new account admin can remove the Global Administrator from the Azure Databricks account and assign other users the account admin role.

### Access the account console

The account console is where account admins manage their Azure Databricks account.

![Default account console view](<../../_media/account_console_azure_b40e99_b4b043.png>)

Account admins can access the account console at <https://accounts.azuredatabricks.net> or by clicking the workspace selector at the top of the workspace UI and selecting **Manage account**.

Account users who are not account admins can only access the account from <https://accounts.azuredatabricks.net>. Upon logging in, the account console opens to a list of their workspaces.

Note

If you are in multiple Microsoft Entra ID tenants, the account console URL will bring you to the Azure Databricks account console in your default tenant. To access the account console of a different tenant, access the account console from within a workspace in your preferred tenant.
