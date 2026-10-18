---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_continuous_deployment/02_Select_a_build_provider"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous deployment for Azure Functions - Select a build provider

[← Requirements](<01_Requirements.md>) · [Configure continuous deployment →](<03_Configure_continuous_deployment.md>) · section 2/5 of [Continuous deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to continuously deploy Azure Functions projects by using the CI/CD workflow supported by your hosting plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment](https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Building your code project is part of the deployment process. The specific build process depends on your specific language stack, operating system, and hosting plan. You can build locally or remotely, depending on your hosting. For more information, see [Remote build](<../functions_deployment_technologies/03_Key_concepts.md#remote-build>).

> **Important**
> For increased security, use a build provider that supports managed identities, such as Azure Pipelines and GitHub Actions. The App Service build service requires you to [enable basic authentication](#enable-basic-authentication-for-deployments) and use text-based credentials.

Azure Functions supports these build providers:

**Azure Pipelines**

Azure Pipelines is one of the services in Azure DevOps and the default build provider for Azure Repos projects. You can also use Azure Pipelines to build projects from GitHub. In Azure Pipelines, there's an [`AzureFunctionApp`](https://learn.microsoft.com/en-us/azure/devops/pipelines/tasks/reference/azure-function-app-v2) task designed specifically for deploying to Azure Functions. This task provides you with control over how the project gets built, packaged, and deployed. Azure Pipelines supports managed identities. 

**GitHub Actions**

The default build provider for GitHub projects is GitHub Actions. It provides you with control over how the project gets built, packaged, and deployed. This provider supports managed identities.

**App Service build service**

The App Service platform provides a native build and deployment service. This service supports local Git deployment, some container deployments, and other deployment sources that Azure Pipelines and GitHub Actions don't support. The deployment site dedicated to your app handles remote builds, packaging, and other maintenance tasks. The deployment endpoint uses the `scm` subdomain, as in `https://myfunctionapp.scm.azurewebsites.net`. You can use this build service only when your deployment can access the deployment endpoint. While you can use identities to connect to the deployment endpoint, many publishing tools require basic authentication instead.

On the Consumption plan, the App Service build service supports only Windows.

This build service is used when you deploy your code project by using Visual Studio, Visual Studio Code, or Azure Functions Core Tools. If you didn't already use one of these tools to deploy code to your function app, you might need to [Enable basic authentication for deployments](#enable-basic-authentication-for-deployments) to use the deployment endpoint.

---

Keep the strengths and limitations of these providers in mind when you enable source control integration. You might need to change your repository source type to take advantage of a specific provider.

Use Azure Pipelines or GitHub Actions to build and deploy your project. These providers support Microsoft Entra identities and use the Flex Consumption package deployment process.

- For Azure Repos, use [Azure Pipelines](<../functions_how_to_azure_devops.md>).
- For GitHub, use [GitHub Actions](<../functions_how_to_github_actions/_index.md>).

The App Service build service doesn't apply to Flex Consumption.

Use a container build provider that can build your Azure Functions image, push it to a container registry, and update your function app to create a revision from the new image. For an end-to-end GitHub Actions workflow, see [Deploy to Azure Container Apps with GitHub Actions](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/github-actions).
