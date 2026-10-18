---
id: "TOOLS/Databricks/MS_Learn/25_Administration/manage_service_principals/07_Manage_tokens_for_a_service_princi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage service principals - Manage tokens for a service principal

[← Manage service principals using the API](<06_Manage_service_principals_using_th.md>) · [overview ↑](<_index.md>) · section 7/7 of [Manage service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to manage service principals for your Azure Databricks account and workspaces. A service principal is an identity that you create in Azure Databricks for use with automated tools, jobs, and applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/manage-service-principals); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Service principals can authenticate to Databricks APIs using either OAuth tokens or personal access tokens (PATs), each with different scopes and security considerations.

Important

Databricks recommends using OAuth tokens for service principal authentication whenever possible for improved security and lifecycle management. Use PATs only when OAuth is not available for your use case.

- **Azure Databricks OAuth tokens**

  - Authenticate to both account-level and workspace-level APIs.
  - OAuth tokens created at the account level can access both account and workspace APIs. OAuth tokens created at the workspace level are scoped to workspace APIs.
  - OAuth is recommended for most scenarios due to enhanced security and automatic token management.
  - For setup instructions, see [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).
  - To restrict a secret to specific API scopes, see  [Scoped OAuth secrets](<../../23_Developers/oauth_m2m/_index.md>).
  - To act as a service principal interactively without an OAuth secret, for example from the CLI, see [Authenticate as a service principal using OAuth OBO](<../../23_Developers/oauth_m2m/_index.md>).
- **Personal access tokens**

  - Authenticate only to workspace-level APIs.
  - Databricks recommends using PATs only when OAuth is not supported.
  - For more information, see the [Authenticate with Azure Databricks personal access tokens (legacy)](<../../23_Developers/pat/_index.md>).

For details on working with Microsoft Managed Service Identities (MSI) or Microsoft Entra ID access tokens, see [Authenticate with Azure managed identities](<../../23_Developers/azure_mi/_index.md>) and [Authenticate with Microsoft Entra service principals](<../../23_Developers/azure_sp/_index.md>) respectively.
