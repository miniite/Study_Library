---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_custom_container"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with containers and Azure Functions

**Learn page, split into 11 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to work with containerized function apps running in Linux containers in an Azure Container Apps environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

<a name="working-with-containers-and-azure-functions"></a>

*[variant: container-apps]*
This article demonstrates the support that Azure Functions provides for containerized function apps that run in an Azure Container Apps environment. For more information, see [Azure Container Apps hosting of Azure Functions](<../../06_Hosting_Scale_and_Networking/functions_container_apps_hosting/_index.md>).

> **Important**
> You can host Azure Functions directly in Azure Container Apps by using the `Microsoft.App` resource provider. By using this integration, you can use all the features and capabilities of Azure Container Apps and benefit from the Functions programming model and event-driven autoscaling.
>
> Use this approach for most containerized workloads. For more information, see [Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/container-apps/functions-overview).

*[variant: azure-functions]*
This article demonstrates the support that Azure Functions provides for function apps that run in Linux containers.

Choose the hosting environment for your containerized function app at the top of this article.

If you want to jump right in, the following article shows you how to create your first function in a Linux container and deploy the image from a container registry to a supported Azure hosting service:

*[variant: container-apps]*
> [Create your first containerized Azure Functions on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-usage)

To learn more about deployments to Azure Container Apps, see [Azure Container Apps hosting of Azure Functions](<../../06_Hosting_Scale_and_Networking/functions_container_apps_hosting/_index.md>).
*[variant: azure-functions]*
> [Create your first containerized Azure Functions](<../../04_Languages_and_Development/functions_deploy_container/_index.md>)
>
>**Important**
>This article currently shows how to connect to the default storage account by using a connection string. For the best security, instead create a managed identity-based connection to Azure Storage using Microsoft Entra authentication. For more information, see [Connections](<../../07_Security_Monitoring_and_Troubleshooting/manage_connections/_index.md>).

<a name="creating-containerized-function-apps"></a>

## Sections (read in order)

1. [Create containerized function apps](<01_Create_containerized_function_apps.md>)
2. [Generate the Dockerfile](<02_Generate_the_Dockerfile.md>)
3. [Create a custom Dockerfile](<03_Create_a_custom_Dockerfile.md>)
4. [Update an image in the registry](<04_Update_an_image_in_the_registry.md>)
5. [Create a containerized function app using the Azure portal](<05_Create_a_containerized_function_ap.md>)
6. [Create a containerized function app using the Azure portal](<06_Create_a_containerized_function_ap.md>)
7. [Work with images in Azure Functions](<07_Work_with_images_in_Azure_Function.md>)
8. [Use Container Apps workload profiles](<08_Use_Container_Apps_workload_profil.md>)
9. [Use application settings](<09_Use_application_settings.md>)
10. [Enable continuous deployment to Azure](<10_Enable_continuous_deployment_to_Az.md>)
11. [Enable SSH connections](<11_Enable_SSH_connections.md>)
