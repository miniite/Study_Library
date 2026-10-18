---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_mi_auth"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure managed identities with Azure Databricks

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up and use Azure managed identities authentication for Azure Databricks to authenticate managed identities for Azure resources with Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-mi-auth); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page shows you how to set up and use Azure managed identities authentication to automate your Azure Databricks accounts and workspaces.

Azure automatically manages identities in Microsoft Entra ID for applications to authenticate with resources that support Microsoft Entra ID authentication, including Azure Databricks accounts and workspaces. This authentication method obtains Microsoft Entra ID tokens without requiring you to manage credentials.

This page walks you through creating a user-assigned managed identity and assigning it to your Azure Databricks account, workspace, and Azure virtual machine (Azure VM). You then install and configure the Databricks CLI on your Azure VM to use Azure managed identities authentication and run commands to automate your Azure Databricks account and workspace.

- For more information about managed identities, see [What are managed identities for Azure resources?](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview).
- For more information about Azure managed identities authentication for Azure Databricks, see [Authenticate with Azure managed identities](<../azure_mi/_index.md>).

Note

Managed identities for Azure resources are different than Microsoft Entra ID managed service principals, which Azure Databricks also supports for authentication. To learn how to use Microsoft Entra ID managed service principals for Azure Databricks authentication instead, see:

- [Authenticate with Microsoft Entra service principals](<../azure_sp/_index.md>)
- [Get Microsoft Entra ID tokens manually](<../aad_token_manual/_index.md>)
- [Sign in with the Azure CLI](<../azure_cli_login.md>)
- [Authenticate with Azure PowerShell](<../azure_powershell_login.md>)

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 5: Create and log in to an Azure VM](<02_Step_5_Create_and_log_in_to_an_Azu.md>)
3. [Step 7: Configure authentication](<03_Step_7_Configure_authentication.md>)
