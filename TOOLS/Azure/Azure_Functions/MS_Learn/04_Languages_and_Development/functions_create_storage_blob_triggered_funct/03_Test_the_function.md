---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_create_storage_blob_triggered_funct/03_Test_the_function"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a function in Azure that's triggered by Blob storage - Test the function

[← Create an Azure Blob storage triggered function](<02_Create_an_Azure_Blob_storage_trigg.md>) · [Clean up resources →](<04_Clean_up_resources.md>) · section 3/4 of [Create a function in Azure that's triggered by Blob storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use Azure Functions to create a serverless function that is invoked by items added to a Blob storage container.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function](https://learn.microsoft.com/en-us/azure/azure-functions/functions-create-storage-blob-triggered-function); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In a new browser window, return to your function app page and select **Log stream**, which displays real-time logging for your app.

1. From the `samples-workitems` container page, select **Upload** > **Browse for files**, browse to a file on your local computer (such as an image file), and choose the file. 

1. Select **Open** and then **Upload**.

1. Go back to your function app logs and verify that the blob has been read.

    >**Note**
    > When your function app runs in the default Consumption plan, there may be a delay of up to several minutes between the blob being added or updated and the function being triggered. If you need low latency in your blob triggered functions, consider one of these [other blob trigger options](<../../07_Security_Monitoring_and_Troubleshooting/storage_considerations/04_Working_with_blobs.md#trigger-on-a-blob-container>).
