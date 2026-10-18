---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_create_storage_blob_triggered_funct/01_Prerequisites_Create_an_Azure_Func"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a function in Azure that's triggered by Blob storage - Prerequisites + Create an Azure Function app

[← overview](<_index.md>) · [Create an Azure Blob storage triggered function →](<02_Create_an_Azure_Blob_storage_trigg.md>) · section 1/4 of [Create a function in Azure that's triggered by Blob storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use Azure Functions to create a serverless function that is invoked by items added to a Blob storage container.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

+ An Azure subscription. If you don't have one, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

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

You've successfully created your new function app. Next, you create a function in the new function app.

<a name="create-function"></a>
