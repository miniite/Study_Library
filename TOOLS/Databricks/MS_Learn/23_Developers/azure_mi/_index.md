---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_mi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Azure managed identities

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up authentication for Azure Databricks by using managed identities for Azure resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Azure managed identities* authentication uses managed identities for Azure resources to authenticate with Azure Databricks. Programmatic calls to Azure Databricks account and workspace operations use this managed identity when working with Azure resources that support managed identities, such as Azure VMs.

- For information about managed identities, see [What are managed identities for Azure resources?](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview).
- To learn how to create a managed identity and give it permission to access Azure Databricks accounts and workspaces, see [Use Azure managed identities with Azure Databricks](<../azure_mi_auth/_index.md>).

Note

Managed identities for Azure resources are different than Microsoft Entra ID service principals, which Azure Databricks also supports for authentication. To learn how to use Microsoft Entra ID service principals for Azure Databricks authentication instead of managed identities for Azure resources, see:

- [Authenticate with Microsoft Entra service principals](<../azure_sp/_index.md>)
- [Authenticate with the Azure CLI](<../azure_cli/_index.md>)
- [Service principals](<../../25_Administration/service_principals.md>)
- [Provision a service principal by using Terraform](<../service_principals_1f882c/_index.md>)
- [Get Microsoft Entra ID tokens manually](<../aad_token_manual/_index.md>)
- [Sign in with the Azure CLI](<../azure_cli_login.md>)
- [Authenticate with Azure PowerShell](<../azure_powershell_login.md>)

Azure managed identities authentication is supported only between properly configured resources that support managed identities–such as Azure virtual machines (Azure VMs)–and Azure Databricks accounts and workspaces.

To configure Azure managed identities authentication with Azure Databricks, you must set the following configuration using one of the supported methods on a properly supported Azure VM:

- The Azure Databricks host.
  - For account operations, specify `https://accounts.azuredatabricks.net`.
  - For workspace operations, specify the [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
- For account operations, the Azure Databricks [account ID](<../../25_Administration/account_settings.md#account-id>).
- The tenant ID of the managed identity.
- The client ID of the managed identity.
- The [Azure resource ID](<../azure_mi_auth/_index.md>).
- Set Azure use managed identities to true.

To perform Azure managed identities authentication with Azure Databricks, integrate the following within your code, based on the participating tool or SDK:

## Sections (read in order)

1. [Environment](<01_Environment.md>)
2. [Profile](<02_Profile.md>)
3. [Terraform](<03_Terraform.md>)
4. [Go](<04_Go.md>)
