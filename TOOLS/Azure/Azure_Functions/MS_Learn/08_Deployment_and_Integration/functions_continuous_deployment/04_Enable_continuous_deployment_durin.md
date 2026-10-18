---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_continuous_deployment/04_Enable_continuous_deployment_durin"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Continuous deployment for Azure Functions - Enable continuous deployment during app creation

[← Configure continuous deployment](<03_Configure_continuous_deployment.md>) · [Enable basic authentication for deployments →](<05_Enable_basic_authentication_for_de.md>) · section 4/5 of [Continuous deployment for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to continuously deploy Azure Functions projects by using the CI/CD workflow supported by your hosting plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment](https://learn.microsoft.com/en-us/azure/azure-functions/functions-continuous-deployment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a function app in the Azure portal, you can configure continuous deployment from GitHub by using GitHub Actions. Configure GitHub Actions on the **Deployment** tab of the **Create Function App** page.

To use a different deployment source or build provider for continuous integration, first create your function app. Then return to the portal and [set up continuous integration in the Deployment Center](#credentials).

For Azure Pipelines, first create your function app and then [configure the pipeline](<../functions_how_to_azure_devops.md>) in Azure DevOps.

Create the function app from a container image, and then configure your CI/CD workflow to publish updated images and create revisions. For more information, see [Create a function app on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-container-apps).
