---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_custom_container/07_Work_with_images_in_Azure_Function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with containers and Azure Functions - Work with images in Azure Functions

[← Create a containerized function app using the Azure portal](<06_Create_a_containerized_function_ap.md>) · [Use Container Apps workload profiles →](<08_Use_Container_Apps_workload_profil.md>) · section 7/11 of [Work with containers and Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Learn how to work with containerized function apps running in Linux containers in an Azure Container Apps environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When your function app container is deployed from a registry, Functions maintains information about the source image.

**Azure CLI**

Use the following commands to get data about the image or change the deployment image used:

- [`az functionapp config container show`](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/container#az-functionapp-config-container-show): returns information about the image used for deployment.

- [`az functionapp config container set`](https://learn.microsoft.com/en-us/cli/azure/functionapp/config/container#az-functionapp-config-container-set): change registry settings or update the image used for deployment, as shown in the previous example.

**Azure portal**

*[variant: container-apps]*

1. In the [Azure portal], locate your function app. In the left menu, select **Settings** > **Configuration**.

1. Under **Image settings**, you can review information about the currently deployed image or change the deployment to a different image. You can also change the container environment allocation settings.

1. To make updates, modify any of the image settings, such as the **Image tag** or container environment allocation settings. Select **Save**.

Based on your changes, a new image is deployed to your app or new allocations are provisioned.
*[variant: azure-functions]*

1. In the [Azure portal], locate your function app. In the left menu, select **Deployment** > **Deployment Center**.

1. Under **Settings**, for **Source**, select **Container registry**. You can review information about the currently deployed image.

1. To make updates, modify any of the image settings, such as the **Full Image Name and Tag**, and then select **Save**.

The new image is deployed to your app based on your new settings.

---

*[variant: container-apps]*
<a name="container-apps-workload-profiles"></a>
