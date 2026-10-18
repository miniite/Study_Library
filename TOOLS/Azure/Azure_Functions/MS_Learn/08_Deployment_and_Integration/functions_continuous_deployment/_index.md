---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_continuous_deployment"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous deployment for Azure Functions

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to continuously deploy Azure Functions projects by using the CI/CD workflow supported by your hosting plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment](https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions enables you to continuously deploy changes from a source control repository to a function app. In this workflow, a code update triggers build, packaging, and deployment from your project to Azure. The supported deployment providers and release strategies depend on the hosting plan.

| Hosting plan | Recommended CI/CD provider | Deployment and release guidance |
| --- | --- | --- |
| Flex Consumption | GitHub Actions or Azure Pipelines | Uses [package deployment](<../functions_deployment_technologies/_index.md>). Deployment slots aren't supported. Use CI/CD release controls and consider [rolling updates](<../flex_consumption_site_updates/_index.md>) for zero-downtime deployments. |
| Elastic Premium, Dedicated, and Consumption | GitHub Actions or Azure Pipelines | Uses [ZIP deployment](<../functions_deployment_technologies/_index.md>). When supported by your app, deploy to a staging slot, validate the update, and then swap the slot into production. |
| Azure Container Apps | Container build and deployment workflow | Deploys a container image. For more information, see [Azure Functions on Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview). |

Select your hosting plan at the top of this article to view the continuous deployment guidance that applies to your function app.

For hosting plans that support deployment slots, configure continuous deployment for a staging slot instead of the production slot. Verify updates in staging, and then [swap the staging slot into production](<../functions_deployment_slots/06_Swap_slots.md#swap-slots>). If you connect directly to a production slot, make sure that only production-quality code reaches the integrated branch.

For Flex Consumption, configure [GitHub Actions](<../functions_how_to_github_actions/_index.md>) or [Azure Pipelines](<../functions_how_to_azure_devops.md>). Because Flex Consumption doesn't support deployment slots, retain your deployment history in source control and your CI/CD system so that you can [recover from a bad deployment](<../functions_rollback_deployments/_index.md>).

For Functions on Azure Container Apps, build and deploy a container image. Deployment slots aren't available. Use [revisions](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/revisions) and consider a [blue-green deployment strategy](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/blue-green-deployment) for zero-downtime releases.

The Deployment Center steps in this article apply to function apps that support App Service source control integration. On the Consumption plan, this integration is supported only on Windows. You can also [configure source control integration by using Azure CLI](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment).

Azure Functions supports these sources for continuous deployment to your app:

**Azure Repos**

Maintain your project code in [Azure Repos](https://azure.microsoft.com/services/devops/repos/), one of the services in Azure DevOps. Supports both Git and Team Foundation Version Control. Used with the [Azure Pipelines build provider](<_index.md>). For more information, see [What is Azure Repos?](https://learn.microsoft.com/en-us/azure/devops/repos/get-started/what-is-repos)

**GitHub**

Maintain your project code in [GitHub](https://github.com). Supported by all [build providers](<_index.md>). For more information, see [GitHub docs](https://docs.github.com/en/get-started).  

**Bitbucket**

Maintain your project code in [Bitbucket](https://bitbucket.org/). Requires the [App Service build service](<_index.md>).

**Local Git**

Maintain your project code in a dedicated Git server that's hosted in the same App Service plan as your function app. This option requires the [App Service build service](<_index.md>). For more information, see [Local Git deployment to Azure App Service](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/deploy-local-git).

--- 

You can also connect your function app to an external Git repository, but this option requires manual synchronization. For more information about deployment options, see [Deployment technologies in Azure Functions](<../functions_deployment_technologies/_index.md>).

>**Note**
> Continuous deployment options covered in this article are specific to code-only deployments. For Azure Functions on Azure Container Apps, see [Azure Functions on Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview). For a custom container hosted by Azure Functions in a Premium or Dedicated plan, see the **Enable continuous deployment of containers to Azure** section in [Work with containers and Azure Functions](<../functions_how_to_custom_container/_index.md>).

Flex Consumption supports continuous deployment from Azure Repos by using [Azure Pipelines](<../functions_how_to_azure_devops.md>) and from GitHub by using [GitHub Actions](<../functions_how_to_github_actions/_index.md>). App Service source control integration, including Bitbucket and Local Git deployments, isn't supported.

For Functions on Azure Container Apps, maintain your source in your preferred repository and use a CI/CD workflow to build and push a container image. Then update your function app to use the new image. For more information, see [Deployment and setup for Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-overview#deployment-and-setup).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Select a build provider](<02_Select_a_build_provider.md>)
3. [Configure continuous deployment](<03_Configure_continuous_deployment.md>)
4. [Enable continuous deployment during app creation](<04_Enable_continuous_deployment_durin.md>)
5. [Enable basic authentication for deployments](<05_Enable_basic_authentication_for_de.md>)
