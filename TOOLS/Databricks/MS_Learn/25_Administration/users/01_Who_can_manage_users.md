---
id: "TOOLS/Databricks/MS_Learn/25_Administration/users/01_Who_can_manage_users"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage users - Who can manage users?

[← overview](<_index.md>) · [Sync users to your Azure Databricks account from your Microsoft Entra ID tenant →](<02_Sync_users_to_your_Azure_Databrick.md>) · section 1/7 of [Manage users](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to manage users in Azure Databricks workspaces as an account admin or workspace admin. You can add, update, or remove users.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To manage users in Azure Databricks, you must be either an *account admin* or a *workspace admin*.

- **Account admins** can add users to the account and assign them admin roles. They can also assign users to workspaces and configure data access for them across workspaces.
- **Workspace admins** can add users to an Azure Databricks workspace, assign them the workspace admin role, and manage access to objects and functionality in the workspace, such as the ability to create clusters or access specified persona-based environments. Adding a user to an Azure Databricks workspace also adds them to the account.

  Workspace admins are members of the `admins` [group](<../groups.md>) in the workspace, which is a reserved group that cannot be deleted.

  Users with a Azure built-in Contributor or Owner role, or custom role with the [required Azure admin permissions](<../admin_concepts/_index.md>) are automatically assigned the workspace admin role when they click **Launch Workspace** in the Azure portal. For more information, see [What are workspace admins?](<../admin_concepts/_index.md>).
