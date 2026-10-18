---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/04_Decorators"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Blob storage trigger for Azure Functions - Decorators

[← Attributes](<03_Attributes.md>) · [Configuration →](<05_Configuration.md>) · section 4/13 of [Azure Blob storage trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/13)** - Learn how to use Azure Function to run your custom code based on changes in an Azure Blob storage container.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Python v2 programming model._

For Python v2 functions defined using decorators, the following properties on the `blob_trigger` decorator define the Blob Storage trigger:

| Property    | Description |
|-------------|-----------------------------|
|`arg_name`       | Declares the parameter name in the function signature. When the function is triggered, this parameter's value has the contents of the queue message. |
|`path`  | The [container](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/storage-blobs-introduction#blob-storage-resources) to monitor.  May be a [blob name pattern](#blob-name-patterns). |
|`connection` | The storage account connection string. |
|`source` | Sets the source of the triggering event. Use `EventGrid` for an [Event Grid-based blob trigger](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>), which provides lower latency. The default is `LogsAndContainerScan`, which uses the standard polling mechanism to detect changes in the container. |

For Python functions defined by using *function.json*, see the [Configuration](#configuration) section.

## Annotations

The `@BlobTrigger` attribute is used to give you access to the blob that triggered the function. Refer to the [trigger example](#example) for details. Use the `source` property to set the source of the triggering event. Use `EventGrid` for an [Event Grid-based blob trigger](<../../03_Tutorials/functions_event_grid_blob_trigger/_index.md>), which provides lower latency. The default is `LogsAndContainerScan`, which uses the standard polling mechanism to detect changes in the container. |
