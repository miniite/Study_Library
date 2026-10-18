---
id: "TOOLS/Databricks/MS_Learn/25_Administration/users"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage users

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage users in Azure Databricks workspaces as an account admin or workspace admin. You can add, update, or remove users.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to add, update, and remove Azure Databricks users.

For an overview of the Azure Databricks identity model, see [Azure Databricks identities](<../users_groups/_index.md>).

To manage access for users, see [Authentication and access control](<../../26_Security_compliance/auth.md>).

Note

When identity attributes are enabled for your account, each user's detail page in the account console includes a read-only **Identity attributes** tab. Identity attributes are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Identity attributes](<../identity_attributes.md>).

Note

This page assumes your workspace has identity federation enabled, which is the default for most workspaces. For information about legacy workspaces without identity federation, see [Legacy workspaces without identity federation](<../users_groups/_index.md>).

## Sections (read in order)

1. [Who can manage users?](<01_Who_can_manage_users.md>)
2. [Sync users to your Azure Databricks account from your Microsoft Entra ID tenant](<02_Sync_users_to_your_Azure_Databrick.md>)
3. [Add users to your account](<03_Add_users_to_your_account.md>)
4. [Assign a user to a workspace](<04_Assign_a_user_to_a_workspace.md>)
5. [Remove a user from a workspace](<05_Remove_a_user_from_a_workspace.md>)
6. [Deactivate a user](<06_Deactivate_a_user.md>)
7. [Manage users using the API](<07_Manage_users_using_the_API.md>)
