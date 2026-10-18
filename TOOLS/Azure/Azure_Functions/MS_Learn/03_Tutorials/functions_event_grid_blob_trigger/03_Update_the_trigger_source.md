---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/03_Update_the_trigger_source"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - Update the trigger source

[← Create a Blob triggered function](<02_Create_a_Blob_triggered_function.md>) · [(Optional) Review the code →](<04_Optional_Review_the_code.md>) · section 3/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You need to switch the trigger source from the default Blob trigger source (container polling) to an event subscription source. 

1. Open the function_app.py project file. You see a definition for the `EventGridBlobTrigger` function with the `blob_trigger` decorator applied. 

1. Update the decorator by adding `source = "EventGrid"`. Your function should now look something like this:

    ```python
    @app.blob_trigger(arg_name="myblob", source="EventGrid", path="samples-workitems",
                               connection="<STORAGE_ACCOUNT>") 
    def EventGridBlobTrigger(myblob: func.InputStream):
    logging.info(f"Python blob trigger function processed blob"
                f"Name: {myblob.name}"
                f"Blob Size: {myblob.length} bytes")
    ```
    
    In this definition, `source = "EventGrid"` indicates that an event subscription to the `samples-workitems` blob container is used as the source of the event that starts the trigger.
