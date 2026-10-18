---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_sp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Microsoft Entra service principals

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up authentication for Azure Databricks by using Microsoft Entra service principals.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

*Microsoft Entra service principal* authentication uses the credentials of a Microsoft Entra service principal to authenticate. To create and manage service principals for Azure Databricks, see:

- [Service principals](<../../25_Administration/service_principals.md>)
- [Provision a service principal by using Terraform](<../service_principals_1f882c/_index.md>)

Note

Databricks recommends using [OAuth machine-to-machine (M2M) authentication](<../oauth_m2m/_index.md>) in most scenarios. OAuth M2M uses OAuth access tokens that are more robust when authenticating only with Azure Databricks. Only use Microsoft Entra service principal authentication when you must authenticate with Azure Databricks and other Azure resources at the same time.

For more information, see [Use Azure managed identities with Azure Databricks](<../azure_mi_auth/_index.md>) and [Authenticate with Azure DevOps on Azure Databricks](<../auth_with_azure_devops.md>).

To configure Microsoft Entra service principal authentication with Azure Databricks, you must set the following associated environment variables, `.databrickscfg` fields, Terraform fields, or `Config` fields:

- The Azure Databricks host.

  - For account operations, specify `https://accounts.azuredatabricks.net`.
  - For workspace operations, Databricks recommends specifying the [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net` and explicitly assigning the Microsoft Entra service principal to the workspace. Alternatively, specify the Azure resource ID. This approach requires Contributor or Owner permissions on the Azure resource, or a custom role with specific Azure Databricks permissions.
- For account operations, the Azure Databricks [account ID](<../../25_Administration/account_settings.md#account-id>).
- The Azure resource ID.
- The tenant ID of the Microsoft Entra service principal.
- The client ID of the Microsoft Entra service principal.
- The client secret of the Microsoft Entra service principal.

To perform Microsoft Entra service principal authentication with Azure Databricks, integrate the following within your code, based on the participating tool or SDK:

## Sections (read in order)

1. [Environment variables](<01_Environment_variables.md>)
2. [Configuration profiles](<02_Configuration_profiles.md>)
3. [Databricks Connect](<03_Databricks_Connect.md>)
4. [Terraform](<04_Terraform.md>)
5. [Databricks SDK for Python](<05_Databricks_SDK_for_Python.md>)
6. [Databricks SDK for Java](<06_Databricks_SDK_for_Java.md>)
7. [Databricks SDK for Go](<07_Databricks_SDK_for_Go.md>)
