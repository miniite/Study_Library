---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/functions_create_first_function_bicep/01_Prerequisites_Review_the_Bicep_fil"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-bicep"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create and deploy Azure Functions resources using Bicep - Prerequisites + Review the Bicep file

[← overview](<_index.md>) · [Deploy the Bicep file →](<02_Deploy_the_Bicep_file.md>) · section 1/3 of [Quickstart: Create and deploy Azure Functions resources using Bicep](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Create and deploy to Azure a simple HTTP triggered serverless function using Bicep.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-bicep](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-first-function-bicep); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

### Azure account

Before you begin, you must have an Azure account with an active subscription. [Create an account for free](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn).

The Bicep file used in this quickstart is from an [Azure Quickstart Template](https://github.com/Azure/azure-quickstart-templates/blob/master/quickstarts/microsoft.web/function-app-flex-managed-identities/main.bicep).

This deployment file creates these Azure resources needed by a function app that securely connects to Azure services:

+ [**Microsoft.Web/sites**](https://learn.microsoft.com/en-us/azure/templates/microsoft.web/sites): creates your function app.
+ [**Microsoft.Web/serverfarms**](https://learn.microsoft.com/en-us/azure/templates/microsoft.web/serverfarms): creates a serverless Flex Consumption hosting plan for your app.
+ [**Microsoft.Storage/storageAccounts**](https://learn.microsoft.com/en-us/azure/templates/microsoft.storage/storageaccounts): creates an Azure Storage account, which is required by Functions.
+ [**Microsoft.Insights/components**](https://learn.microsoft.com/en-us/azure/templates/microsoft.insights/components): creates an Application Insights instance for monitoring your app. 
+ [**Microsoft.OperationalInsights/workspaces**](https://learn.microsoft.com/en-us/azure/templates/microsoft.operationalinsights/workspaces): creates a workspace required by Application Insights.
+ [**Microsoft.ManagedIdentity/userAssignedIdentities**](https://learn.microsoft.com/en-us/azure/templates/microsoft.managedidentity/userassignedidentities): creates a user-assigned managed identity that's used by the app to authenticate with other Azure services using Microsoft Entra. 
+ [**Microsoft.Authorization/roleAssignments**](https://learn.microsoft.com/en-us/azure/templates/microsoft.authorization/roleassignments): creates role assignments to the user-assigned managed identity, which provide the app with least-privilege access when connecting to other Azure services.

Deployment considerations:

+ The storage account is used to store important app data, including the application code deployment package. This deployment creates a storage account that is accessed using Microsoft Entra ID authentication and managed identities. Identity access is granted on a least-permissions basis.
+ The Bicep file defaults to creating a C# app that uses .NET 8 in an isolated process. For other languages, use the `functionAppRuntime` and `functionAppRuntimeVersion` parameters to specify the specific language and version on which to run your app. Make sure to select your programming language at the [top](#top) of the article.
