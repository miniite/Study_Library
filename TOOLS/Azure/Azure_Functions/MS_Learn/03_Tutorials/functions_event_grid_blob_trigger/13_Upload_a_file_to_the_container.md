---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/13_Upload_a_file_to_the_container"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - Upload a file to the container

[← Create the event subscription](<12_Create_the_event_subscription.md>) · [Clean up resources →](<14_Clean_up_resources.md>) · section 13/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can upload a file from your computer to your blob storage container by using Visual Studio Code. 

1. In Visual Studio Code, press F1 to open the command palette and type `Azure Storage: Upload Files...`. 

1. In the **Open** dialog box, choose a file, preferably a text file, and select **Upload** .

1. Provide the following information at the prompts:  

    | Setting      | Suggested value  | Description |
    | ------------ | ---------------- | ----------- |
    | **Enter the destination directory of this upload** | default | Accept the default value of `/`, which is the container root. |
    | **Select a resource** | Storage account name | Choose the name of the storage account you created in a previous step. |
    | **Select a resource type** | **Blob Containers** | You're uploading to a blob container. |
    | **Select Blob Container** | **samples-workitems** | This value is the name of the container you created in a previous step. |
   
Browse your local file system to find a file to upload, then select the **Upload** button to upload the file.

## Verify the function in Azure

When you upload a file to the **samples-workitems** container, the function triggers. You can verify the function by checking the following items on the Azure portal: 

1. In your storage account, go to the **Events** page, select **Event Subscriptions**, and you should see that an event was delivered. There might be up to a five-minute delay for the event to show up on the chart. 
  
1. Back in your function app page in the portal, under **Functions** find your function and select **Invocations and more**. You should see traces written from your successful function execution.
