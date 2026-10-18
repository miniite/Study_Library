---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_create_container_registry"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-container-registry"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a function app in a local Linux container

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-container-registry)

<!-- explainer:start -->
> **From Microsoft Learn** - Get started with Azure Functions by creating a containerized function app on your local computer and publishing the image to a container registry.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-container-registry](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-container-registry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to use Azure Functions Core tools to create your first function in a Linux container on your local computer, verify the function locally, and then publish the containerized function to a container registry. From a container registry, you can easily deploy your containerized functions to Azure. 

For a complete example of deploying containerized functions to Azure, which include the steps in this article, see one of the following articles:

+ [Create your first containerized Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-usage)
+ [Create your first containerized Azure Functions](<../../04_Languages_and_Development/functions_deploy_container/_index.md>)

You can also create a function app in the Azure portal by using an existing containerized function app from a container registry. For more information, see [Azure portal create using containers](<../functions_how_to_custom_container/_index.md>).

## Sections (read in order)

1. [Choose your development language + Prerequisites](<01_Choose_your_development_language_P.md>)
2. [Create and test the local functions project](<02_Create_and_test_the_local_function.md>)
3. [Build the container image and verify locally](<03_Build_the_container_image_and_veri.md>)
4. [Publish the container image to a registry](<04_Publish_the_container_image_to_a_r.md>)
