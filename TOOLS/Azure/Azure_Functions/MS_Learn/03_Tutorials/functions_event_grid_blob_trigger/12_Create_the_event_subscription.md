---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/12_Create_the_event_subscription"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - Create the event subscription

[← Build the endpoint URL](<11_Build_the_endpoint_URL.md>) · [Upload a file to the container →](<13_Upload_a_file_to_the_container.md>) · section 12/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An event subscription, powered by Azure Event Grid, raises events based on changes in the subscribed blob container. This event is then sent to the blob extension endpoint for your function. After you create an event subscription, you can't update the endpoint URL. 

1. In Visual Studio Code, choose the Azure icon in the Activity bar. In **Resources**, expand your subscription, expand **Storage accounts**, right-click the storage account you created earlier, and select **Open in portal**.

1. Sign in to the [Azure portal](https://portal.azure.com) and make a note of the **Resource group** for your storage account. Create your other resources in the same group to make it easier to clean up resources when you're done. 

1. Select the **Events** option from the left menu.

    ![Add storage account event](<../../_media/functions_event_grid_local_dev_add_event_3330cd.png>)

1. In the **Events** window, select the **+ Event Subscription** button, and provide values from the following table into the **Basic** tab:  

    | Setting      | Suggested value  | Description |
    | ------------ | ---------------- | ----------- |
    | **Name** | *myBlobEventSub* | Name that identifies the event subscription. Use the name to quickly find the event subscription. |
    | **Event Schema** | **Event Grid Schema** | Use the default schema for events. |
    | **System Topic Name** | *samples-workitems-blobs* | Name for the topic, which represents the container. The topic is created with the first subscription, and you use it for future event subscriptions. |
    | **Filter to Event Types** | *Blob Created*| 
    | **Endpoint Type** |  **Web Hook** | The blob storage trigger uses a web hook endpoint. |
    | **Endpoint** | Your Azure-based URL endpoint | Use the URL endpoint that you built, which includes the key value. |

1. Select **Confirm selection** to validate the endpoint URL. 
1. Select the **Filters** tab and provide the following information to the prompts:

    | Setting                      | Suggested value                                                             | Description                                                                                                                                                                                         |
    |------------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | **Enable subject filtering** | *Enabled*                                                                   | Enables filtering on which blobs can trigger the function.                                                                                                                                          |
    | **Subject Begins With**      | **`/blobServices/default/containers/<CONTAINER_NAME>/blobs/<BLOB_PREFIX>`** | Replace `<CONTAINER_NAME` and `<BLOB_PREFIX>` with values you choose. This setting triggers the subscription only for blobs that start with `BLOB_PREFIX` and are in the `CONTAINER_NAME` container. |
    | **Subject Ends With**        | *.txt*                                                                      | Ensures that the function is only triggered by blobs ending with `.txt`.                                                                                                                           |

    For more information on filtering to specific blobs, see [Event Filtering for Azure Event Hubs](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/event-filtering).

1. Select **Create** to create the event subscription.
