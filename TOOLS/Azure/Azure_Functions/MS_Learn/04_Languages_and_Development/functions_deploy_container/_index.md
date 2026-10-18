---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_deploy_container"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create your first containerized Azure Functions

**Learn page, split into 7 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container)

<!-- explainer:start -->
> **From Microsoft Learn** - Get started by deploying your first function app from a Linux image in a container registry to Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-deploy-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you create a function app running in a Linux container and deploy it to Azure Functions. 

Deploying your function code to Azure Functions in a container requires [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>) or [Dedicated (App Service) plan](<../../06_Hosting_Scale_and_Networking/dedicated_plan.md>) hosting. Completing this article incurs costs of a few US dollars in your Azure account, which you can minimize by [cleaning-up resources](#clean-up-resources) when you're done.

> **Tip**
> For most containerized workloads, host your function apps in Azure Container Apps instead of in a Premium or Dedicated plan. Container Apps provides a fully managed, serverless environment with built-in event-driven scaling, scale-to-zero, and GPU support. To get started, see [Create your first containerized functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-usage).

## Sections (read in order)

1. [Choose your development language + Prerequisites](<01_Choose_your_development_language_P.md>)
2. [Create and test the local functions project](<02_Create_and_test_the_local_function.md>)
3. [Build the container image and verify locally](<03_Build_the_container_image_and_veri.md>)
4. [Publish the container image to a registry](<04_Publish_the_container_image_to_a_r.md>)
5. [Create supporting Azure resources for your function](<05_Create_supporting_Azure_resources.md>)
6. [Create and configure a function app on Azure with the image](<06_Create_and_configure_a_function_ap.md>)
7. [Verify your functions on Azure](<07_Verify_your_functions_on_Azure.md>)
