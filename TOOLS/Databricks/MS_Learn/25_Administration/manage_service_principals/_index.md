---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_service_principals"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage service principals

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage service principals for your Azure Databricks account and workspaces. A service principal is an identity that you create in Azure Databricks for use with automated tools, jobs, and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to manage service principals for your Azure Databricks account and workspaces.

For an overview of service principals, see [Service principals](<../service_principals.md>).

Note

This page assumes your workspace has identity federation enabled, which is the default for most workspaces. For information about legacy workspaces without identity federation, see [Legacy workspaces without identity federation](<../users_groups/_index.md>).

## Sections (read in order)

1. [Sync service principals to your Azure Databricks account from your Microsoft Entra ID tenant + Add service principals to your account](<01_Sync_service_principals_to_your_Az.md>)
2. [Assign a service principal to a workspace](<02_Assign_a_service_principal_to_a_wo.md>)
3. [Remove a service principal from a workspace](<03_Remove_a_service_principal_from_a.md>)
4. [Deactivate a service principal](<04_Deactivate_a_service_principal.md>)
5. [Remove service principals from your Azure Databricks account](<05_Remove_service_principals_from_you.md>)
6. [Manage service principals using the API](<06_Manage_service_principals_using_th.md>)
7. [Manage tokens for a service principal](<07_Manage_tokens_for_a_service_princi.md>)
