---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials/functions_event_grid_blob_trigger/04_Optional_Review_the_code"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/03_Tutorials"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Trigger Azure Functions on blob containers by using an event subscription - (Optional) Review the code

[← Update the trigger source](<03_Update_the_trigger_source.md>) · [Prepare local storage emulation →](<05_Prepare_local_storage_emulation.md>) · section 4/14 of [Tutorial: Trigger Azure Functions on blob containers by using an event subscription](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/14)** - This tutorial shows how to create a low-latency, event-driven trigger on an Azure Blob Storage container using an Event Grid event subscription.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Open the generated `EventGridBlobTrigger.cs` file. You see a definition for an `EventGridBlobTrigger` function that looks something like this: 

In this definition, `Source = BlobTriggerSource.EventGrid` indicates that an event subscription to the blob container (in the example `PathValue`) is the source of the event that starts the trigger. 
Open the generated `EventGridBlobTrigger.java` file. You see a definition for an `EventGridBlobTrigger` function that looks something like this: 

```java
    @FunctionName("EventGridBlobTrigger")
    @StorageAccount("<STORAGE_ACCOUNT>")
    public void run(
        @BlobTrigger(name = "content", source = "EventGrid", path = "samples-workitems/{name}", dataType = "binary") byte[] content,
        @BindingName("name") String name,
        final ExecutionContext context
    ) {
        context.getLogger().info("Java Blob trigger function processed a blob. Name: " + name + "\n  Size: " + content.length + " Bytes");
    }
```

In this definition, `source = EventGrid` indicates that an event subscription to the `samples-workitems` blob container is the source of the event that starts the trigger. 
In the `EventGridBlobTrigger` folder, open the `function.json` file and find a binding definition like this with a `type` of `blobTrigger` and a `source` of `EventGrid`: 

The `path` indicates that the `samples-workitems` blob container is the source of the event that starts the trigger. 
Open the generated `EventGridBlobTrigger.js` file. You see a definition for a function that looks something like this: 

In this definition, a `source` of `EventGrid` indicates that an event subscription to the `samples-workitems` blob container is the source of the event that starts the trigger. 
Open the generated `EventGridBlobTrigger.ts` file. You see a definition for a function that looks something like this: 

In this definition, a `source` of `EventGrid` indicates that an event subscription to the `samples-workitems` blob container is the source of the event that starts the trigger. 
Open _main.go_ and review the `app.Blob` registration. The `sdk.WithPath` option identifies the monitored container, `sdk.WithConnection` identifies the storage connection setting, and `sdk.WithSource("EventGrid")` selects an Event Grid event subscription as the trigger source.

## Upgrade the Storage extension

To use the Event Grid-based Blob Storage trigger, you need version 5.x or later of the Azure Functions Storage extension.

To upgrade your project to the required extension version, run this [`dotnet add package`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-add-package) command in the Terminal window:

```bash
dotnet add package Microsoft.Azure.Functions.Worker.Extensions.Storage.Blobs 
```

1. Open the `host.json` project file, and review the `extensionBundle` element. 

1. If `extensionBundle.version` isn't at least `3.3.0`, replace the `extensionBundle` element with this version:

   ```json
   "extensionBundle": {
       "id": "Microsoft.Azure.Functions.ExtensionBundle",
       "version": "[4.0.0, 5.0.0)"
   }
   ```
