---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/08_Create_the_function_app"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - Create the function app

[← Prepare the Azure Storage account](<07_Prepare_the_Azure_Storage_account.md>) · [Update application settings →](<09_Update_application_settings.md>) · section 8/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these steps to create a function app in the Flex Consumption plan. When you host your app in a Flex Consumption plan, Blob Storage triggers must use event subscriptions.   

1. In the command palette, enter **Azure Functions: Create function app in Azure...(Advanced)**.

1. Follow the prompts and provide this information:

   | Prompt |  Selection |
   | ------ |  ----------- |
   | **Enter a globally unique name for the new function app** | Type a globally unique name that identifies your new function app and then select Enter. Valid characters for a function app name are `a-z`, `0-9`, and `-`. |
   | **Select a hosting plan** | Choose **Flex Consumption**, which is the recommended [hosting plan](<../../01_Overview_and_Resources/functions_scale/_index.md>) for serverless hosting. |
   | **Select a location for new resources** | Select a location in a [region](https://azure.microsoft.com/regions/) near you or near other services that your functions access. |
   | **Select a runtime stack**| Select the language version you currently run locally. |
   | **Select an instance size** | Select **512**. You can always [change the instance size](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/13_Configure_instance_memory.md#configure-instance-memory>) setting to a larger size later. |
   | **Enter the maximum instance count** | Select the default value of **100**, which limits the total scale-out of your app. You can also choose a different value between 1 and 1,000.  |
   | **Select a resource group**  | Select **Create new resource group** and accept the default or enter another name for the new group that's unique in your subscription.| 
   | **Select resource authentication type** | Select **Managed identity** so that your app connects to remote resources by using Microsoft Entra ID authentication instead of using shared secrets (connection strings and keys), which are less secure. |
   | **Select a user assigned identity** | Select **Create new user-assigned identity**. | 
   | **Select a location for new resources** | Select the same region as the storage account you created. If for some reason this region isn't supported by the Flex Consumption play, it isn't displayed. In that case, choose a nearby [region](https://azure.microsoft.com/regions/) instead. For more information, see [View currently supported regions](<../../06_Hosting_Scale_and_Networking/flex_consumption_how_to/18_View_currently_supported_regions.md#view-currently-supported-regions>).|
   | **Select a storage account** | Choose the name of the storage account you created. |
   | **Select an Application Insights resource for your app** | Choose **Create new Application Insights resource** and at the prompt provide the name for the instance used to store runtime data from your functions.| 

    A notification appears after your function app is created. Select **View Output** in this notification to view the creation results, including the Azure resources that you created.

## Deploy your function code

> **Important**
> Deploying to an existing function app always overwrites the contents of that app in Azure.

1. In the command palette, enter and then select **Azure Functions: Deploy to Function App**.  

1. Select the function app you just created. When prompted about overwriting previous deployments, select **Deploy** to deploy your function code to the new function app resource.

1. When deployment is completed, select **View Output** to view the creation and deployment results, including the Azure resources that you created. If you miss the notification, select the bell icon in the lower-right corner to see it again.

    ![Screenshot of the View Output window.](<../../_media/function_create_notifications_01417a.png>)
