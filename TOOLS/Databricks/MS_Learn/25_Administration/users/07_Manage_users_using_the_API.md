---
id: "TOOLS/Databricks/MS_Learn/25_Administration/users/07_Manage_users_using_the_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage users - Manage users using the API

[← Deactivate a user](<06_Deactivate_a_user.md>) · [overview ↑](<_index.md>) · section 7/7 of [Manage users](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to manage users in Azure Databricks workspaces as an account admin or workspace admin. You can add, update, or remove users.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/users); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins and workspace admins can manage users in the Azure Databricks account and workspaces using Databricks APIs.

### Manage users in the account using the API

Admins can add and manage users in the Azure Databricks account using the Account Users API. Account admins and workspace admins invoke the API using a different endpoint URL:

- Account admins use `{account-domain}/api/2.1/accounts/{account_id}/scim/v2/`.
- Workspace admins use `{workspace-domain}/api/2.0/account/scim/v2/`.

For details, see the [Account Users API](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1).

### Manage users in the workspace using the API

Account and workspace admins can use the Workspace Assignment API to assign users to workspaces. The Workspace Assignment API is supported through the Azure Databricks account and workspaces.

- Account admins use `{account-domain}/api/2.0/accounts/{account_id}/workspaces/{workspace_id}/permissionassignments`.
- Workspace admins use `{workspace-domain}/api/2.0/preview/permissionassignments/principals/{user_id}`.

See [Workspace Assignment API](https://docs.databricks.com/api/account/workspaceassignment).

Note

For legacy workspaces without identity federation, workspace admins can use the [Workspace Users API](https://docs.databricks.com/api/workspace/users) to assign users to their workspaces.
