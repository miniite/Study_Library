---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_create_function_app_portal/01_Prerequisites_Create_a_function_ap"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a function app in the Azure portal - Prerequisites + Create a function app

[← overview](<_index.md>) · [Next steps →](<02_Next_steps.md>) · section 1/2 of [Create a function app in the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to create a function app for serverless execution in Azure Functions using the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites



## Sign in to Azure

Sign in to the [Azure portal](https://portal.azure.com) by using your Azure account.

You must have a function app to host the execution of your functions. A function app lets you group functions as a logical unit for easier management, deployment, scaling, and sharing of resources. 

Use these steps to create your function app and related Azure resources in the Azure portal. 

1. In the [Azure portal](https://portal.azure.com), from the menu or the **Home** page, select **Create a resource**.

1. Select **Get started** and then **Create** under **Function App**.

1. Under **Select a hosting option**, choose **Flex Consumption** > **Select**.   

1. On the **Basics** page, use the function app settings as specified in the following table:

    | Setting      | Suggested value  | Description |
    | ------------ | ---------------- | ----------- |
    | **Subscription** | Your subscription | The subscription in which you create your new function app. |
    | **[Resource Group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-resource-manager/management/overview)** |  *myResourceGroup* | Name for the new resource group in which you create your function app. |
    | **Function App name** | Globally unique name | Name that identifies your new function app. Valid characters are `a-z` (case insensitive), `0-9`, and `-`.  |
    |**Region**| Preferred region | Select a [region](https://azure.microsoft.com/regions/) that's near you or near other services that your functions can access. Unsupported regions aren't displayed. For more information, see [View currently supported regions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-how-to#view-currently-supported-regions).|
    | **Runtime stack** | Preferred language | Choose one of the supported language runtime stacks. In-portal editing using Visual Studio Code for the Web is currently only available for Node.js, PowerShell, and Python apps. C# class library and Java functions must be [developed locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-development-environments).  |
    |**Version**| Language version | Choose a supported version of your language runtime stack. |
    |**Instance size** | Default | Determines the amount of instance memory allocated for each instance of your app. For more information, see [Instance sizes](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/flex-consumption-plan#instance-sizes).|

1. On the **Storage** page, accept the default behavior of creating a new [default host storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/storage-considerations) or choose to use an existing storage account.

6. On the **Monitoring** page, make sure that **Enable Application Insights** is selected. Accept the default to create a new Application Insights instance, or else choose to use an existing instance. When you create an Application Insights instance, you're also asked to select a Log Analytics **Workspace**.

7. On the **Authentication** page, change the **Authentication type** to **Managed identity** for all resources. With this option, a user-assigned managed identity is also created that your app uses to access these Azure resources using Microsoft Entra ID authentication. Managed identities with Microsoft Entra ID provides the highest level of security for connecting to Azure resources.   

8. Accept the default options in the remaining tabs and then select **Review + create** to review the app configuration you chose.

9. When you're satisfied, select **Create** to provision and deploy the function app and related resources.

10. Select the **Notifications** icon in the upper-right corner of the portal and watch for the **Deployment succeeded** message.

11. Select **Go to resource** to view your new function app. You can also select **Pin to dashboard**. Pinning makes it easier to return to this function app resource from your dashboard.

    ![Screenshot of deployment notification.](<../../_media/function_app_create_notification_new_31ca6a.png>) 
1. From the Azure portal menu or the **Home** page, select **Create a resource**.

1. In the **New** page, select **Function App**.

1. Under **Select a hosting option**, select **Consumption** > **Select** to create your app in the default **Consumption** plan. In this [serverless](https://azure.microsoft.com/overview/serverless-computing/) hosting option, you pay only for the time your functions run. [Premium plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-premium-plan) also offers dynamic scaling. When you run in an App Service plan, you must manage the [scaling of your function app](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale). 

1. On the **Basics** page, use the function app settings as specified in the following table:

    | Setting      | Suggested value  | Description |
    | ------------ | ---------------- | ----------- |
    | **Subscription** | Your subscription | The subscription under which you create your new function app. |
    | **[Resource Group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-resource-manager/management/overview)** |  *myResourceGroup* | Name for the new resource group in which you create your function app. You should create a new resource group because there are [known limitations when creating new function apps in an existing resource group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale#limitations-for-creating-new-function-apps-in-an-existing-resource-group).|
    | **Function App name** | Globally unique name | Name that identifies your new function app. Valid characters are `a-z` (case insensitive), `0-9`, and `-`. To guarantee a unique app name, you can optionally enable **Secure unique default hostname**, which is currently in preview.|
    | **Runtime stack** | Preferred language | Choose a runtime that supports your favorite function programming language. In-portal editing is only available for JavaScript, PowerShell, Python, TypeScript, and C# script.<br/>To create a C# Script app that supports in-portal editing, you must choose a runtime **Version** that supports the **in-process model**.<br/>C# class library and Java functions must be [developed locally](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-development-environments).  |
    |**Version**| Version number | Choose the version of your installed runtime. |
    |**Region**| Preferred region | Select a [region](https://azure.microsoft.com/regions/) that's near you or near other services that your functions can access. |
    |**Operating system**| Windows | An operating system is preselected for you based on your runtime stack selection, but you can change the setting if necessary. In-portal editing is only supported on Windows. |

1. Accept the default options in the remaining tabs, including the default behavior of creating a new storage account on the **Storage** tab and a new Application Insight instance on the **Monitoring** tab. You can also choose to use an existing storage account or Application Insights instance.

1. Select **Review + create** to review the app configuration you chose, and then select **Create** to provision and deploy the function app.

1. Select the **Notifications** icon in the upper-right corner of the portal and watch for the **Deployment succeeded** message.

1. Select **Go to resource** to view your new function app. You can also select **Pin to dashboard**. Pinning makes it easier to return to this function app resource from your dashboard.

    ![Screenshot of deployment notification.](<../../_media/function_app_create_notification_new_31ca6a.png>)
1. From the Azure portal menu or the **Home** page, select **Create a resource**.

1. In the **New** page, select **Compute** > **Function App**.

1. Under **Select a hosting option**, select **Functions Premium** > **Select** to create your app in a [Premium plan](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-premium-plan). In this [serverless](https://azure.microsoft.com/overview/serverless-computing/) hosting option, you pay only for the time your functions run. To learn more about different hosting plans, see [Overview of plans](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale#overview-of-plans). 

1. On the **Basics** page, use the function app settings as specified in the following table:

    | Setting      | Suggested value  | Description |
    | ------------ | ---------------- | ----------- |
    | **Subscription** | Your subscription | The subscription under which this new function app is created. |
    | **[Resource Group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-resource-manager/management/overview)** |  *myResourceGroup* | Name for the new resource group in which to create your function app. |
    | **Function App name** | Globally unique name | Name that identifies your new function app. Valid characters are `a-z` (case insensitive), `0-9`, and `-`. To guarantee a unique app name, you can optionally enable **Secure unique default hostname**, which is currently in preview. |
    |**Do you want to deploy code or container image?**| Code | Option to publish code files or a Docker container. |
    | **Operating system** | Preferred OS | Choose either Linux or Windows. |
    | **Runtime stack** | Preferred language | Choose a runtime that supports your favorite function programming language. |
    | **Version** | Supported language version | Choose a supported version of your function programming language. |
    |**Region**| Preferred region | Choose a [region](https://azure.microsoft.com/regions/) near you or near other services your functions access. |

1. Under **Environment details** for either **Windows Plan** or **Linux Plan**, select **Create new**, **Name** your App Service plan, and select a **Pricing plan**. The default pricing plan is **EP1**, where EP stands for _elastic premium_. To learn more, see the [list of Premium SKUs](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-premium-plan#available-instance-skus). When running JavaScript functions on a Premium plan, you should choose an instance that has fewer vCPUs. For more information, see [Choose single-core Premium plans](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-node#considerations-for-javascript-functions). 

1. Unless you want to enable [**Zone Redundancy**](https://learn.microsoft.com/en-us/azure/reliability/reliability-functions), keep the default value of **Disabled**.    

1. Select **Next: Storage**. On the **Storage** page, create the default host [storage account](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/storage/common/storage-account-create) required by your function app. Storage account names must be between 3 and 24 characters in length and only can contain numbers and lowercase letters. You can also use an existing account, which must meet the [storage account requirements](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/storage-considerations#storage-account-requirements).

1. Unless you're enabling virtual network integration, select **Next: Monitoring** to skip the **Networking** tab. On the **Monitoring** page, enter the following settings:

    | Setting      | Suggested value  | Description |
    | ------------ | ---------------- | ----------- |
    | Enable Application Insights | Yes | Enables built-in Application Insight integration for monitoring your functions code. | 
    | **[Application Insights](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-monitoring)** | Default | Creates an Application Insights resource of the same *App name* in the nearest supported region. By expanding this setting, you can change the **New resource name** or choose a different **Location** in an [Azure geography](https://azure.microsoft.com/global-infrastructure/geographies/) to store your data.|

1. Select **Review + create** to accept the defaults for the remaining pages and review the app configuration selections.

1. On the **Review + create** page, review your settings, and then select **Create** to provision and deploy the function app.

1. Select the **Notifications** icon in the upper-right corner of the portal and watch for the **Deployment succeeded** message.

1. Select **Go to resource** to view your new function app. You can also select **Pin to dashboard**. Pinning makes it easier to return to this function app resource from your dashboard.

    ![Deployment notification](<../../_media/function_app_create_notification2_7a213a.png>)

> **Note**
> The content in this article isn't relevant to the currently selected hosting plan. To choose a different plan, use the selector at the top of this article. For a comparison of all hosting plans, see [Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale).

Create function apps in the Dedicated (App Service) plan by using the standard App Service creation flow. For guidance, see [Create an App Service app in the Azure portal](https://learn.microsoft.com/en-us/azure/azure-functions/../app-service/quickstart-custom-container).

> **Note**
> The content in this article isn't relevant to the currently selected hosting plan. To choose a different plan, use the selector at the top of this article. For a comparison of all hosting plans, see [Azure Functions hosting options](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-scale).

Function apps hosted on Azure Container Apps use a different creation flow. For guidance, see [Create a function app on Azure Container Apps](https://learn.microsoft.com/en-us/azure/azure-functions/../container-apps/functions-container-apps).
