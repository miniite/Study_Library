---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_deploy_container_apps"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first containerized functions on Azure Container Apps

**Learn page, split into 8 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps)

<!-- explainer:start -->
> **From Microsoft Learn** - Get started with Azure Functions on Azure Container Apps by deploying your first function app from a Linux image in a container registry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you create a function app running in a Linux container and deploy it to an Azure Container Apps environment from a container registry. By deploying to Container Apps, you're able to integrate your function apps into cloud-native microservices. For more information, see [Azure Container Apps hosting of Azure Functions](<../../06_Hosting_Scale_and_Networking/functions_container_apps_hosting/_index.md>).

> **Important**
> You can host Azure Functions directly in Azure Container Apps by using the `Microsoft.App` resource provider. By using this integration, you can use all the features and capabilities of Azure Container Apps and benefit from the Functions programming model and event-driven autoscaling.
>
> Use this approach for most containerized workloads. For more information, see [Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/functions-overview).

This article shows you how to create functions running in a Linux container and deploy the container to a Container Apps environment. 

Completing this quickstart incurs a small cost of a few USD cents or less in your Azure account, which you can minimize by [cleaning-up resources](#clean-up-resources) when you're done.

## Sections (read in order)

1. [Choose your development language + Prerequisites](<01_Choose_your_development_language_P.md>)
2. [Create and test the local functions project](<02_Create_and_test_the_local_function.md>)
3. [Build the container image and verify locally](<03_Build_the_container_image_and_veri.md>)
4. [Publish the container image to a registry](<04_Publish_the_container_image_to_a_r.md>)
5. [Create supporting Azure resources for your function](<05_Create_supporting_Azure_resources.md>)
6. [Create and configure a function app on Azure with the image](<06_Create_and_configure_a_function_ap.md>)
7. [Update application settings](<07_Update_application_settings.md>)
8. [Verify your functions on Azure](<08_Verify_your_functions_on_Azure.md>)
