---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference/03_Deployment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions developer guide - Deployment

[← Development tools](<02_Development_tools.md>) · [Connect to services →](<04_Connect_to_services.md>) · section 3/5 of [Azure Functions developer guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn the Azure Functions concepts and techniques that you need to develop functions in Azure, across all programming languages and bindings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you publish your code project to Azure, you're essentially deploying your project to an existing function app resource. A function app provides an execution context in Azure in which your functions run. As such, it's the unit of deployment and management for your functions. From an Azure Resource perspective, a function app is equivalent to a site resource (`Microsoft.Web/sites`) in Azure App Service, which is equivalent to a web app. 

A function app is composed of one or more individual functions that you manage, deploy, and scale together. All of the functions in a function app share the same [pricing plan](<../../01_Overview_and_Resources/functions_scale/_index.md>), [deployment method](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>), and [runtime version](<../../06_Hosting_Scale_and_Networking/functions_versions/_index.md>). For more information, see [How to manage a function app](<../../06_Hosting_Scale_and_Networking/functions_how_to_use_azure_function_app_setti/_index.md>). 

When the function app and any other required resources don't already exist in Azure, you need to create these resources before you can deploy your project files. You can create these resources in one of these ways:
+ During [Visual Studio](<../functions_develop_vs/07_Publish_to_Azure.md#publish-to-azure>) publishing   
+ Using [Visual Studio Code](<../functions_develop_vs_code/_index.md>)

+ Programmatically using [Azure CLI](https://learn.microsoft.com/en-us/azure/azure-functions/scripts/functions-cli-create-serverless), [Azure PowerShell](<../../02_Quickstarts_and_Samples/create_resources_azure_powershell.md#create-a-serverless-function-app-for-c>), [ARM templates](<../../02_Quickstarts_and_Samples/functions_create_first_function_resource_mana.md>), or [Bicep files](<../../02_Quickstarts_and_Samples/functions_create_first_function_bicep/_index.md>)

+ In the [Azure portal](<../functions_create_function_app_portal/_index.md>)

In addition to tool-based publishing, Functions supports other technologies for deploying source code to an existing function app. For more information, see [Deployment technologies in Azure Functions](<../../08_Deployment_and_Integration/functions_deployment_technologies/_index.md>).
