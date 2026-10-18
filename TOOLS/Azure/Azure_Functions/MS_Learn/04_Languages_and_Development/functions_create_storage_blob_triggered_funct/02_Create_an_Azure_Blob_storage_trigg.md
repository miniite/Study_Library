---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_create_storage_blob_triggered_funct/02_Create_an_Azure_Blob_storage_trigg"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a function in Azure that's triggered by Blob storage - Create an Azure Blob storage triggered function

[← Prerequisites + Create an Azure Function app](<01_Prerequisites_Create_an_Azure_Func.md>) · [Test the function →](<03_Test_the_function.md>) · section 2/4 of [Create a function in Azure that's triggered by Blob storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use Azure Functions to create a serverless function that is invoked by items added to a Blob storage container.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In your function app, select **Overview**, and then select **+ Create** under **Functions**.

1. Under **Select a template**, choose the **Blob trigger** template and select **Next**.

1. In **Template details**, configure the new trigger with the settings as specified in this table, then select **Create**:

    | Setting | Suggested value | Description |
    |---|---|---|
    | **Job type** | Append to app | You only see this setting for a Python v2 app. | 
    | **New Function** | Unique in your function app | Name of this blob triggered function. |
    | **Path**   | samples-workitems/{name}    | Location in Blob storage being monitored. The file name of the blob is passed in the binding as the _name_ parameter.  |
    | **Storage account connection** | AzureWebJobsStorage | You can use the storage account connection already being used by your function app, or create a new one.  |

    Azure creates the Blob Storage triggered function based on the provided values. Next, create the **samples-workitems** container.

## Create the container

1. Return to the **Overview** page for your function app, select your **Resource group**, then find and select the storage account in your resource group.

1. In the storage account page, select **Data storage** > **Containers** > **+ Container**. 

1. In the **Name** field, type `samples-workitems`, and then select **Create** to create a container.

1. Select the new `samples-workitems` container, which you use to test the function by uploading a file to the container.
