---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples/create_resources_azure_powershell"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/02_Quickstarts_and_Samples"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/create-resources-azure-powershell"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create function app resources in Azure using PowerShell

**Learn page** · `sample` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/create-resources-azure-powershell)

<!-- explainer:start -->
> **From Microsoft Learn** - Azure PowerShell scripts that show you how to create the Azure resources required to host your functions code in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/create-resources-azure-powershell](https://learn.microsoft.com/en-us/azure/azure-functions/create-resources-azure-powershell); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure PowerShell example scripts in this article create function apps and other resources required to host your functions in Azure. A function app provides an execution context in which your functions are executed. All functions running in a function app share the same resources and connections, and they're all scaled together. 

After the resources are created, you can deploy your project files to the new function app. To learn more, see [Deployment methods](<../08_Deployment_and_Integration/functions_deployment_technologies/01_Deployment_methods.md#deployment-methods>).

Every function app requires your PowerShell scripts to create the following resources:

| Resource | cmdlet | Description |
| --- | --- | --- |
| Resource group | [New-AzResourceGroup](https://learn.microsoft.com/en-us/powershell/module/az.resources/new-azresourcegroup) | Creates a [resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/overview) in which you'll create your function app. |
| Storage account |  [New-AzStorageAccount](https://learn.microsoft.com/en-us/powershell/module/az.storage/new-azstorageaccount) |  Creates a [storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-account-create) used by your function app. Storage account names must be between 3 and 24 characters in length and can contain numbers and lowercase letters only. You can also use an existing account, which must meet the [storage account requirements](<../07_Security_Monitoring_and_Troubleshooting/storage_considerations/02_Storage_account_requirements.md#storage-account-requirements>). | 
| App Service plan | [New-AzFunctionAppPlan](https://learn.microsoft.com/en-us/powershell/module/az.functions/new-azfunctionappplan) | Explicitly creates a hosting plan, which defines how resources are allocated to your function app. Used only when hosting in a Premium or Dedicated plan. You won't use this cmdlet when hosting in a serverless [Consumption plan](<../06_Hosting_Scale_and_Networking/consumption_plan.md>), since Consumption plans are created when you run `New-AzFunctionApp`. For more information, see [Azure Functions hosting options](<../01_Overview_and_Resources/functions_scale/_index.md>). |
| Function app | [New-AzFunctionApp](https://learn.microsoft.com/en-us/powershell/module/az.functions/new-azfunctionapp) | Creates the function app using the required resources. The `-Name` parameter must be a globally unique name across all of Azure App Service. Valid characters in `-Name` are `a-z` (case insensitive), `0-9`, and `-`.  Most examples create a function app that supports C# functions. You can change the language by using the `-Runtime` parameter, with supported values of `DotNet`, `Java`, `Node`, `PowerShell`, and `Python`. Use the `-RuntimeVersion` to choose a [specific language version](<../04_Languages_and_Development/supported_languages/01_Languages_by_runtime_version.md#languages-by-runtime-version>). | 

This article contains the following examples:

* [Create a serverless function app for C#](#create-a-serverless-function-app-for-c)
* [Create a serverless function app for Python](#create-a-serverless-function-app-for-python)
* [Create a scalable function app in a Premium plan](#create-a-scalable-function-app-in-a-premium-plan)
* [Create a function app in a Dedicated plan](#create-a-function-app-in-a-dedicated-plan)
* [Create a function app with a named Storage connection](#create-a-function-app-with-a-named-storage-connection)
* [Create a function app with an Azure Cosmos DB connection](#create-a-function-app-with-an-azure-cosmos-db-connection)
* [Create a function app with continuous deployment](#create-a-function-app-with-continuous-deployment)
* [Create a serverless Python function app and mount file share](#create-a-serverless-python-function-app-and-mount-file-share)

## Prerequisites

## Create a serverless function app for C# 

The following script creates a serverless C# function app in the default Consumption plan:

## Create a serverless function app for Python

The following script creates a serverless Python function app in a Consumption plan:

## Create a scalable function app in a Premium plan

The following script creates a C# function app in an Elastic Premium plan that supports [dynamic scale](<../05_Triggers_and_Bindings/event_driven_scaling/_index.md>):

## Create a function app in a Dedicated plan

The following script creates a function app hosted in a Dedicated plan, which isn't scaled dynamically by Functions: 

## Create a function app with a named Storage connection

The following script creates a function app with a named Storage connection in application settings:

## Create a function app with an Azure Cosmos DB connection

The following script creates a function app and a connected Azure Cosmos DB account:

## Create a function app with continuous deployment

The following script creates a function app that has continuous deployment configured to publish from a public GitHub repository:

## Create a serverless Python function app and mount file share

The following script creates a Python function app on Linux and creates and mounts an external Azure Files share:

Mounted file shares are only supported on Linux. For more information, see [Mount file shares](<../07_Security_Monitoring_and_Troubleshooting/storage_considerations/08_Mount_file_shares.md#mount-file-shares>).

## Clean up resources

In the preceding steps, you created Azure resources in a resource group. If you don't expect to need these resources in the future, delete the resource group by running the following PowerShell command:

```azurepowershell
Remove-AzResourceGroup -Name myResourceGroup
```

This command might take a minute to run.

## Next steps

For more information on Azure PowerShell, see [Azure PowerShell documentation](https://learn.microsoft.com/en-us/powershell/azure).
