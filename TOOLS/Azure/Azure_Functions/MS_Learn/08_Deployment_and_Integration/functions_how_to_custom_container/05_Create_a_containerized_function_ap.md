---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration/functions_how_to_custom_container/05_Create_a_containerized_function_ap"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/08_Deployment_and_Integration"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with containers and Azure Functions - Create a containerized function app using the Azure portal

[← Update an image in the registry](<04_Update_an_image_in_the_registry.md>) · [Create a containerized function app using the Azure portal →](<06_Create_a_containerized_function_ap.md>) · section 5/11 of [Work with containers and Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Learn how to work with containerized function apps running in Linux containers in an Azure Container Apps environment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container](https://learn.microsoft.com/en-us/azure/azure-functions/functions-how-to-custom-container); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a function app in the [Azure portal], you can choose to deploy the function app from an image in a container registry. To learn how to create a containerized function app in a container registry, see [Create your function app in a container](#create-your-function-app-in-a-container).

The following steps create and deploy an existing containerized function app from a container registry.

1. From the Azure portal menu or the **Home** page, select **Create a resource**.

1. In the **New** page, select **Web** > **Function App**.

1. Under **Select a hosting option**, choose **Functions Premium** > **Select**.

    This action creates a function app hosted by Azure Functions in the [Premium plan](<../../06_Hosting_Scale_and_Networking/functions_premium_plan/_index.md>), which supports dynamic scaling. You can also choose to run in an **App Service plan**, but in this kind of dedicated plan you must manage the [scaling of your function app](<../../01_Overview_and_Resources/functions_scale/_index.md>).

1. On the **Basics** page, use the function app settings as specified in the following table:

    | Setting | Suggested value | Description |
    | ------------ | ---------------- | ----------- |
    | **Subscription** | Your subscription | The subscription in which you create your function app. |
    | **[Resource Group](https://learn.microsoft.com/en-us/azure/azure-functions/../azure-resource-manager/management/overview)** | *myResourceGroup* | Name for the new resource group in which you create your function app. You should create a resource group because there are [known limitations when creating new function apps in an existing resource group](<../../01_Overview_and_Resources/functions_scale/10_Limitations_for_creating_new_funct.md#limitations-for-creating-new-function-apps-in-an-existing-resource-group>). |
    | **Function App name** | An app name | Name that identifies your new function app. Valid characters are `a-z` (case insensitive), `0-9`, and `-`. |
    | **Secure unique default hostname** | Enabled | Enable this feature so you don't have to worry about domain name collisions, regardless of your app name. |
    | **Do you want to deploy code or container image?**| Container image | Deploy a containerized function app from a registry. To create a function app in registry, see [Create a function app in a local Linux container](<../functions_create_container_registry/_index.md>). |
    | **Region** | Preferred region | Select a [region](https://azure.microsoft.com/regions/) that's near you or near other services that your functions can access. |
    | **Linux plan** | New plan (default) | Creates a new Premium plan to host your app. You can also choose an existing premium plan. |
    | **Pricing plan** | Elastic Premium EP1 | `EP1` is the most affordable plan. You can choose a larger plan if you need to. |
    | **Zone Redundancy** | Disabled | You don't need this feature in a nonproduction app. |

1. Accept the default options of creating a new storage account on the **Storage** tab and a new Application Insight instance on the **Monitoring** tab. You can also choose to use an existing storage account or Application Insights instance.

1. Select **Review + create** to review the app configuration selections.

1. On the **Review + create** page, review your settings, and then select **Create** to provision the function app using a default base image.

1. After your function app resource is created, select **Go to resource**. In the function app page, select **Deployment Center**.

1. In the **Deployment Center**, you can connect your container registry as the source of the image. You can also enable GitHub Actions or Azure Pipelines for more robust continuous deployment of updates to your container in the registry.
*[variant: container-apps]*
<a name="azure-portal-create-using-containers"></a>
