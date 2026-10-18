---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deployment_technologies/01_Deployment_methods"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deployment technologies in Azure Functions - Deployment methods

[← overview](<_index.md>) · [Deployment technology availability →](<02_Deployment_technology_availability.md>) · section 1/13 of [Deployment technologies in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/13)** - Learn the different ways you can deploy code to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deployment-technologies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The deployment technology you use to publish code to your function app in Azure depends on your specific needs and the point in the development cycle. For example, during development and testing, you can deploy directly from your development tool, such as Visual Studio Code. When your app is in production, you're more likely to publish continuously from source control or by using an automated publishing pipeline, which can include validation and testing.  

The following table describes the available deployment methods for your code project.

| Deployment type | Methods | Best for... |
| --- | --- | --- |
| Tools-based | [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source#az-functionapp-deployment-source-config-zip)<br>[Visual Studio Code publish](<../../04_Languages_and_Development/functions_develop_vs_code/_index.md>)<br>[Visual Studio publish](<../../04_Languages_and_Development/functions_develop_vs/07_Publish_to_Azure.md#publish-to-azure>)<br>[Core Tools publish](<../../04_Languages_and_Development/functions_run_local/_index.md>) | Deployments during development and other improvised deployments. Deploying your code on-demand by using [local development tools](<../../04_Languages_and_Development/functions_develop_local/01_Local_development_environments.md#local-development-environments>). |
| Platform-managed | [Deployment Center (CI/CD)](<../functions_continuous_deployment/_index.md>)<br>[Container deployments](<../functions_how_to_custom_container/09_Use_application_settings.md#enable-continuous-deployment-to-azure>) | Continuous deployment (CI/CD) from source control or from a container registry. The hosting platform manages deployments. |
| External pipelines | [Azure Pipelines](<../functions_how_to_azure_devops.md>)<br>[GitHub Actions](<../functions_how_to_github_actions/_index.md>) | Production pipelines that include validation, testing, and other actions that must run as part of an automated deployment. The pipeline manages deployments. |

Use the best technology for your specific scenario. For supported hosting plans, many of the deployment methods use zip deployment.
