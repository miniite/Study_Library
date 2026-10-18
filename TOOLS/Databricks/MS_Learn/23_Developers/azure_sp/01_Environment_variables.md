---
id: "TOOLS/Databricks/MS_Learn/23_Developers/azure_sp/01_Environment_variables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Authenticate with Microsoft Entra service principals - Environment variables

[← overview](<_index.md>) · [Configuration profiles →](<02_Configuration_profiles.md>) · section 1/7 of [Authenticate with Microsoft Entra service principals](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to set up authentication for Azure Databricks by using Microsoft Entra service principals.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/auth/azure-sp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use environment variables for a specific Azure Databricks authentication type with a tool or SDK, see [Authorize access to Azure Databricks resources](<../auth.md>) or the tool's or SDK's documentation. See also [Environment variables and fields for unified authentication](<../env_vars.md>) and the [Authentication method priority](<../unified_auth.md#order-of-eval>).

For [account-level operations](https://docs.databricks.com/api/account), set the following environment variables:

- `DATABRICKS_HOST`, set to the value of your Azure Databricks account console URL, `https://accounts.azuredatabricks.net`.
- `DATABRICKS_ACCOUNT_ID`
- `ARM_TENANT_ID`
- `ARM_CLIENT_ID`
- `ARM_CLIENT_SECRET`

For [workspace-level operations](https://docs.databricks.com/api/workspace), set the following environment variables:

- `DATABRICKS_HOST`, set to the value of your Azure Databricks [per-workspace URL](<../../05_Workspace_UI/workspace_details.md#per-workspace-url>), for example `https://adb-1234567890123456.7.azuredatabricks.net`.
- `ARM_TENANT_ID`
- `ARM_CLIENT_ID`
- `ARM_CLIENT_SECRET`

Databricks recommends using `DATABRICKS_HOST` and explicitly assigning the Microsoft Entra service principal to the workspace. Alternatively, use `DATABRICKS_AZURE_RESOURCE_ID` with the Azure resource ID. This approach requires Contributor or Owner permissions on the Azure resource, or a custom role with specific Azure Databricks permissions.
