---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/05_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Blob storage trigger for Azure Functions - Configuration

[← Decorators](<04_Decorators.md>) · [Metadata →](<06_Metadata.md>) · section 5/13 of [Azure Blob storage trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/13)** - Learn how to use Azure Function to run your custom code based on changes in an Azure Blob storage container.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Python v1 programming model._

**Model v4**

The following table explains the properties that you can set on the `options` object passed to the `app.storageBlob()` method.

| Property | Description |
|---------|----------------------|
|**path** | The [container](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/storage-blobs-introduction#blob-storage-resources) to monitor.  May be a [blob name pattern](#blob-name-patterns). |
|**connection** | The name of an app setting or setting collection that specifies how to connect to Azure Blobs. See [Connections](#connections).|
|**source** | Sets the source of the triggering event. Use `EventGrid` for an [Event Grid-based blob trigger](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>), which provides lower latency. The default is `LogsAndContainerScan`, which uses the standard polling mechanism to detect changes in the container. |

**Model v3**

The following table explains the binding configuration properties that you set in the *function.json* file.

| Property | Description |
|---------|----------------------|
|**type** | Must be set to `blobTrigger`. This property is set automatically when you create the trigger in the Azure portal.|
|**direction** | Must be set to `in`. This property is set automatically when you create the trigger in the Azure portal. Exceptions are noted in the [usage](#usage) section. |
|**name** |  The name of the variable that represents the blob in function code. |
|**path** | The [container](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/storage-blobs-introduction#blob-storage-resources) to monitor.  May be a [blob name pattern](#blob-name-patterns). |
|**connection** | The name of an app setting or setting collection that specifies how to connect to Azure Blobs. See [Connections](#connections).|
|**source** | Sets the source of the triggering event. Use `EventGrid` for an [Event Grid-based blob trigger](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>), which provides lower latency. The default is `LogsAndContainerScan`, which uses the standard polling mechanism to detect changes in the container. |

---

The following table explains the binding configuration properties that you set in the *function.json* file.

|function.json property |Description|
|---------|----------------------|
|**type** | Must be set to `blobTrigger`. This property is set automatically when you create the trigger in the Azure portal.|
|**direction** | Must be set to `in`. This property is set automatically when you create the trigger in the Azure portal. Exceptions are noted in the [usage](#usage) section. |
|**name** |  The name of the variable that represents the blob in function code. |
|**path** | The [container](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/storage-blobs-introduction#blob-storage-resources) to monitor.  May be a [blob name pattern](#blob-name-patterns). |
|**connection** | The name of an app setting or setting collection that specifies how to connect to Azure Blobs. See [Connections](#connections).|
|**source** | Sets the source of the triggering event. Use `EventGrid` for an [Event Grid-based blob trigger](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>), which provides lower latency. The default is `LogsAndContainerScan`, which uses the standard polling mechanism to detect changes in the container. |

See the [Example section](#example) for complete examples.

> **Tip**
> For a complete working example that uses an Event Grid-based blob trigger with connection, source, and output binding configuration, see [Respond to blob storage events using Azure Functions](<../../02_Quickstarts_and_Samples/scenario_blob_storage_events/_index.md>).
