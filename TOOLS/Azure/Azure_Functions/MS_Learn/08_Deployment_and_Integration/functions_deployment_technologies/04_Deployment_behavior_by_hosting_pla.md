---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/04_Deployment_behavior_by_hosting_pla"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Deployment behavior by hosting plan - Flex Consumption package deployment

[← Key concepts](<03_Key_concepts.md>) · [Deployment behavior by hosting plan - ZIP deployment →](<05_Deployment_behavior_by_hosting_pla.md>) · section 4/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Package deployment is the only code deployment technology supported for apps on a [Flex Consumption plan](<../../06_Hosting_Scale_and_Networking/flex_consumption_plan/_index.md>). The deployment process stores a ready-to-run .zip package in the app's deployment container, and the function app runs directly from that package.

>**How to use it:** Deploy by using the [Visual Studio Code](<../../04_Languages_and_Development/functions_develop_vs_code/_index.md>) publish feature, or from the command line by using [Azure Functions Core Tools](<../../04_Languages_and_Development/functions_run_local/_index.md>) or the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip). The [Azure DevOps task](<../functions_how_to_azure_devops.md#deploy-your-app>) and [GitHub Action](<../functions_how_to_github_actions/_index.md>) similarly select the correct package deployment behavior when they detect a Flex Consumption app.
>
> When you create a Flex Consumption app, you must specify a deployment storage (blob) container as well as an authentication method to it. By default the same storage account as the `AzureWebJobsStorage` connection is used, with a connection string as the authentication method. Thus, your [deployment settings](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/12_Configure_deployment_settings.md#configure-deployment-settings>) are configured during app create time without any need of application settings.

>**When to use it:** Use package deployment for all Flex Consumption code deployments. No other code deployment technology is supported.

>**Where app content is stored:** When you create a Flex Consumption function app, you specify a [deployment storage container](<../../04_Languages_and_Development/functions_infrastructure_as_code/07_Deployment_sources.md#deployment-sources>). The deployment service stores the processed, ready-to-run package in this container. Push deployment tools first send the source package to the app's deployment endpoint; they don't upload directly to the deployment container. To change the storage location, open the **Deployment settings** page in the Azure portal or use the [Azure CLI](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/12_Configure_deployment_settings.md#configure-deployment-settings>).

The underlying platform API is sometimes identified as `OneDeploy`. Infrastructure-as-code definitions expose this implementation through the literal `/onedeploy` resource name. You don't need to select or configure this API when you deploy by using supported development tools or CI/CD providers.

> **Tip**
> A **Flex Consumption Deployment** diagnostic tool is available in the Azure portal. Open your Flex Consumption app, select **Diagnose and solve problems**, and search for `Flex Consumption Deployment`. This tool displays detailed information about your deployments, including deployment history, package status, and troubleshooting recommendations.
