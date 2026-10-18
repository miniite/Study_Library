---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/configure_networking_how_to/01_Restrict_your_storage_account_to_a"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# How to use a secured storage account with Azure Functions - Restrict your storage account to a virtual network

[← overview](<_index.md>) · [Secure storage during function app creation →](<02_Secure_storage_during_function_app.md>) · section 1/3 of [How to use a secured storage account with Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use a secured storage account in a virtual network as the default storage account for a function app in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to](https://learn.microsoft.com/en-us/azure/azure-functions/configure-networking-how-to); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a function app, you either create a new storage account or link to an existing one. Keep these considerations in mind when working with secured storage account. 

+ To create a function app that uses an existing secured storage account as the default storage account, you must create your app either in the [Azure portal](https://portal.azure.com) or by using [ARM template](<../../04_Languages_and_Development/functions_infrastructure_as_code/13_Secured_deployments.md#secured-deployments>) or [Bicep](<../../04_Languages_and_Development/functions_infrastructure_as_code/13_Secured_deployments.md#secured-deployments>) deployments.
+ When using a secured storage account with a dynamic scale plan, you should host your functions in the [Flex Consumption plan](<../flex_consumption_plan/_index.md>). This plan supports both secured storage accounts and managed identity-based connections to storage, which is the most secure connection option.    
+ All tiers of both the [Dedicated (App Service) plan](<../dedicated_plan.md>) and the [Elastic Premium plan](<../functions_premium_plan/_index.md>) also support secure storage accounts. However, there are trade-offs when using managed identities to connect from a Premium plan app. For more information, see [Create an app without Azure Files](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/07_Create_an_app_without_Azure_Files.md#create-an-app-without-azure-files>). 
+ The [Consumption plan](<../consumption_plan.md>) doesn't support virtual networks, so you can't connect to a secured storage account when running in the Consumption plan. To take advantage of serverless function hosting, you should instead recreate your app to run in Flex Consumption plan.
+ This article currently shows you how to create a function app in a Premium plan that connects to a secured storage account using the storage account connection string. To provide the best protection of storage account credentials, you should instead use managed identities when connecting to a storage account. Instead follow the [Quickstart: Create and deploy functions to Azure Functions using the Azure Developer CLI](<../../02_Quickstarts_and_Samples/create_first_function_azure_developer_cli/_index.md>) to create a function app in the Flex Consumption plan that connects to a new secured storage account using managed identities. 
+ For a list of all restrictions on storage accounts, see [Storage account requirements](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>).
