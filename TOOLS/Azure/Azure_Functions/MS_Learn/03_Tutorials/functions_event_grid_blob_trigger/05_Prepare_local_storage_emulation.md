---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/05_Prepare_local_storage_emulation"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - Prepare local storage emulation

[← (Optional) Review the code](<04_Optional_Review_the_code.md>) · [Run the function locally →](<06_Run_the_function_locally.md>) · section 5/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Visual Studio Code uses Azurite to emulate Azure Storage services when running locally. Use Azurite to emulate the Azure Blob Storage service during local development and testing. 

1. If you haven't already done so, install the [Azurite v3 extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=Azurite.azurite). 

1. Verify that the *local.settings.json* file has `"UseDevelopmentStorage=true"` set for `AzureWebJobsStorage`. This setting tells Core Tools to use Azurite instead of a real storage account connection when running locally. 

1. Press F1 to open the command palette, type `Azurite: Start`, and press Enter. This action starts the Azurite Blob Storage service emulator.

1. Select the Azure icon in the Activity bar, expand **Workspace** > **Attached Storage Accounts** > **Local Emulator**, right-click **Blob Containers**, select **Create Blob Container...**, enter the name `samples-workitems`, and press Enter.
 
    ![Screenshot showing how to select Create Blob Container in the local emulation in Visual Studio Code.](<../../_media/create_blob_container_3163c3.png>)
 
1. Expand **Blob Containers** > **samples-workitems** and select **Upload files...**.
 
    ![Screenshot showing how to select Upload Files in the samples-workitems container in local emulation in Visual Studio Code.](<../../_media/upload_file_blob_container_e28b0e.png>)

1. Choose a file to upload to the locally emulated container. Your function processes this file later to verify and debug your function code. A text file might work best with the Blob trigger template code.
