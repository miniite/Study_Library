---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/05_Deployment_behavior_by_hosting_pla"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Deployment behavior by hosting plan - ZIP deployment

[← Deployment behavior by hosting plan - Flex Consumption package deployment](<04_Deployment_behavior_by_hosting_pla.md>) · [Deployment behavior by hosting plan - External package URL →](<06_Deployment_behavior_by_hosting_pla.md>) · section 5/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

ZIP deployment is the default and recommended deployment technology for function apps on the Consumption, Elastic Premium, and Dedicated (App Service) plans. The end result is a ready-to-run .zip package that your function app runs on. It differs from [external package URL](#external-package-url) in that the platform is responsible for remote building and storing your app content.

>**How to use it:** Deploy by using your preferred client tool: [Visual Studio Code](<../../04_Languages_and_Development/functions_develop_vs_code/_index.md>), [Visual Studio](<../../04_Languages_and_Development/functions_develop_vs/07_Publish_to_Azure.md#publish-to-azure>), or from the command line by using [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) or the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip). The [Azure DevOps task](<../functions_how_to_azure_devops.md#deploy-your-app>) and [GitHub Action](<../functions_how_to_github_actions/_index.md>) similarly use ZIP deployment.
>
>When you use ZIP deployment, you can set your app to [run from package](<../deployment_zip_push/07_Run_functions_from_the_deployment.md#run-functions-from-the-deployment-package>). To run from package, set the [`WEBSITE_RUN_FROM_PACKAGE`](<../../11_Reference/functions_app_settings/_index.md>) application setting value to `1`. We recommend ZIP deployment. It yields faster loading times for your applications, and it's the default for Visual Studio Code, Visual Studio, and the Azure CLI.

>**When to use it:** ZIP deployment is the default and recommended deployment technology for function apps on the Windows Consumption, Windows and Linux Elastic Premium, and Windows and Linux App Service (Dedicated) plans.

>**Where app content is stored:** App content from a ZIP deployment is by default stored on the file system, which Azure might back by Azure Files from the storage account you specify when creating the function app. In Linux Consumption, the app content is instead persisted on a blob in the storage account specified by the `AzureWebJobsStorage` app setting, and the app setting `WEBSITE_RUN_FROM_PACKAGE` takes on the value of the blob URL.
