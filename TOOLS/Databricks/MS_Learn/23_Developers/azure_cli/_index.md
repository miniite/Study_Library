---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_cli"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with the Azure CLI

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-cli)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up authentication for Azure Databricks by using the Azure CLI.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-cli](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Azure CLI* authentication uses the Azure CLI to authenticate the signed-in user or Microsoft Entra ID service principal.

Note

Azure Databricks managed service principals are managed directly within Azure Databricks. Microsoft Entra ID managed service principals are managed in Microsoft Entra ID, which requires additional permissions. Databricks recommends you use *OAuth machine-to-machine (M2M)* authentication with Azure Databricks managed service principals in most scenarios instead of Azure CLI authentication with Microsoft Entra ID service principals. However, Databricks recommends that you use Azure CLI authentication with Microsoft Entra ID service principals in cases where you must authenticate with Azure Databricks and other Azure resources at the same time.

To use OAuth M2M authentication with Azure Databricks managed service principals instead of Azure CLI authentication with Microsoft Entra ID service principals, skip this page and see [Authorize service principal access to Azure Databricks with OAuth](<../oauth_m2m/_index.md>).

To configure with Azure Databricks, you must do the following:

1. Have the [Authenticate with the Azure CLI](#) installed locally.
2. Use the Azure CLI to log in to Azure Databricks by running the `az login` command. See [Sign in with the Azure CLI](<../azure_cli_login.md>).
3. Set the following associated environment variables, `.databrickscfg` fields, Terraform fields, or `Config` fields:
   - The Azure Databricks host.
     - For account operations, specify `https://accounts.azuredatabricks.net`.
     - For workspace operations, specify the [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
   - For account operations, the Azure Databricks [account ID](<../../25_Administration/account_settings.md#account-id>).

To perform Azure CLI authentication with Azure Databricks, integrate the following within your code, based on the participating tool or SDK:

## Sections (read in order)

1. [Environment](<01_Environment.md>)
2. [Profile](<02_Profile.md>)
3. [Connect](<03_Connect.md>)
4. [Terraform](<04_Terraform.md>)
5. [Python](<05_Python.md>)
6. [Java](<06_Java.md>)
7. [Go](<07_Go.md>)
