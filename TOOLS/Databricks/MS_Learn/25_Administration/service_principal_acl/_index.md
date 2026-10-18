---
id: "TOOLS/Databricks/MS_Learn/25_Administration/service_principal_acl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Roles for managing service principals

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to control access to service principals in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl](https://learn.microsoft.com/en-us/azure/databricks/security/auth/access-control/service-principal-acl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to manage roles on service principals in your Azure Databricks account.

A service principal is an identity that you create in Azure Databricks for use with automated tools, jobs, and applications. Service principals give automated tools and scripts API-only access to Azure Databricks resources, providing greater security than using users or groups.

You can grant Azure Databricks users, service principals, and account groups access to use a service principal. This allows users to run jobs as the service principal, instead of as their identity. This prevents jobs from failing if a user leaves your organization or a group is modified.

For an overview of service principals see [Service principals](<../service_principals.md>).

## Sections (read in order)

1. [Service principal roles](<01_Service_principal_roles.md>)
2. [Manage service principal roles using the account console](<02_Manage_service_principal_roles_usi.md>)
3. [Manage service principal roles using the workspace admin settings page](<03_Manage_service_principal_roles_usi.md>)
4. [Manage service principal roles using the Databricks CLI](<04_Manage_service_principal_roles_usi.md>)
