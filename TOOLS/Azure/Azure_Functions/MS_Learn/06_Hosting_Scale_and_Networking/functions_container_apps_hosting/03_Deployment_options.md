---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking/functions_container_apps_hosting/03_Deployment_options"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/06_Hosting_Scale_and_Networking"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Container Apps hosting of Azure Functions - Deployment options

[← Functions in containers](<02_Functions_in_containers.md>) · [Managed identity authorization →](<04_Managed_identity_authorization.md>) · section 3/7 of [Azure Container Apps hosting of Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn about how you can use Azure Functions on Azure Container Apps to host and manage containerized function apps in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting](https://learn.microsoft.com/en-us/azure/azure-functions/functions-container-apps-hosting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions currently supports the following methods of deploying a containerized function app to Azure Container Apps:

+ [Apache Maven](https://github.com/microsoft/azure-maven-plugins/wiki/Azure-Functions:-Configuration-Details#properties-for-azure-container-apps-hosting-of-azure-functions)
+ [ARM templates](https://learn.microsoft.com/en-us/azure/templates/microsoft.web/sites?pivots=deployment-language-arm-template)
+ [Azure CLI](<../../08_Deployment_and_Integration/functions_deploy_container_apps/_index.md>)
+ [Azure Developer CLI (azd)](https://github.com/Azure/azure-functions-on-container-apps/tree/main/samples/azdtemplates)
+ [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/09_Deploy_containers.md#deploy-containers>)
+ [Azure Pipeline tasks](https://github.com/Azure/azure-functions-on-container-apps/tree/main/samples/AzurePipelineTasks)
+ [Azure portal](https://aka.ms/funconacablade)
+ [Bicep files](https://github.com/Azure/azure-functions-on-container-apps/tree/main/samples/Biceptemplates)
+ [GitHub Actions](https://github.com/Azure/azure-functions-on-container-apps/tree/main/samples/GitHubActions)
+ [Visual Studio Code](https://github.com/Azure/azure-functions-on-container-apps/tree/main/samples/VSCode%20Sample)

You can continuously deploy your containerized apps from source code using either [Azure Pipelines](<../../08_Deployment_and_Integration/functions_how_to_azure_devops.md#deploy-a-container>) or [GitHub Actions](https://github.com/Azure/azure-functions-on-container-apps/tree/main/samples/GitHubActions). The continuous deployment feature of Functions isn't currently supported when deploying to Container Apps.
