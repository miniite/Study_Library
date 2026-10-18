---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_service_principals/06_Manage_service_principals_using_th"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage service principals - Manage service principals using the API

[← Remove service principals from your Azure Databricks account](<05_Remove_service_principals_from_you.md>) · [Manage tokens for a service principal →](<07_Manage_tokens_for_a_service_princi.md>) · section 6/7 of [Manage service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to manage service principals for your Azure Databricks account and workspaces. A service principal is an identity that you create in Azure Databricks for use with automated tools, jobs, and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admins and workspace admins can manage service principals in the Azure Databricks account and workspaces using Databricks APIs. To manage roles on a service principal using the API, see [Manage service principal roles using the Databricks CLI](<../service_principal_acl/_index.md>).

### Manage service principals in the account using the API

Admins can add and manage service principals in the Azure Databricks account using the Account Service Principals API. Account admins and workspace admins invoke the API using a different endpoint URL:

- Account admins use `{account-domain}/api/2.1/accounts/{account_id}/scim/v2/`.
- Workspace admins use `{workspace-domain}/api/2.0/account/scim/v2/`.

For details, see the [Account Service Principals API](https://learn.microsoft.com/en-us/azure/databricks/reference/scim-2-1).

### Manage service principals in the workspace using the API

Account and workspace admins can use the Workspace Assignment API to assign service principals to workspaces. The Workspace Assignment API is supported through the Azure Databricks account and workspaces.

- Account admins use `{account-domain}/api/2.0/accounts/{account_id}/workspaces/{workspace_id}/permissionassignments`.
- Workspace admins use `{workspace-domain}/api/2.0/preview/permissionassignments/principals/{principal_id}`.

See [Workspace Assignment API](https://docs.databricks.com/api/account/workspaceassignment).

Note

For legacy workspaces without identity federation, workspace admins can use the [Workspace Service Principals API](https://docs.databricks.com/api/workspace/serviceprincipals) to assign service principals to their workspaces.
