---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_triggers_bindings/03_SDK_types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions triggers and bindings - SDK types

[← Supported bindings](<02_Supported_bindings.md>) · [Agent bindings →](<04_Agent_bindings.md>) · section 3/6 of [Azure Functions triggers and bindings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use triggers and bindings to connect your Azure function to online events and cloud-based services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions binding extensions use Azure service SDKs to connect to Azure services. The specific SDK types used by bindings can affect how you work with the data in your functions. Some bindings support SDK-specific types that provide richer functionality and better integration with the service, while others use more generic types like strings or byte arrays. When available, using SDK-specific types can provide benefits such as better type safety, easier data manipulation, and access to service-specific features.

This table indicates binding extensions that currently support SDK types:

| Extension | Types| Support level |
| --- | --- | --- |
| [Azure Blob Storage][blob-sdk-types] | `BlobClient`<br/>`BlobContainerClient`<br/>`BlockBlobClient`<br/>`PageBlobClient`<br/>`AppendBlobClient` | Trigger: GA<br/>Input: GA |
| [Azure Cosmos DB][cosmos-sdk-types] | `CosmosClient`<br/>`Database`<br/>`Container` | Input: GA |
| [Azure Event Grid][eventgrid-sdk-types] | `CloudEvent`<br/>`EventGridEvent` | Trigger: GA |
| [Azure Event Hubs][eventhub-sdk-types] | `EventData`<br/>`EventHubProducerClient` | Trigger: GA |
| [Azure Queue Storage][queue-sdk-types] | `QueueClient`<br/>`QueueMessage` | Trigger: GA |
| [Azure Service Bus][servicebus-sdk-types] | `ServiceBusClient`<br/>`ServiceBusReceiver`<br/>`ServiceBusSender`<br/>`ServiceBusMessage` | Trigger: GA |
| [Azure Table Storage][tables-sdk-types] | `TableClient`<br/>`TableEntity` | Input: GA |

Considerations for SDK types:

+ When using [binding expressions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns) that rely on trigger data, SDK types for the trigger itself cannot be used.
+ For output scenarios where you might use an SDK type, create and work with SDK clients directly instead of using an output binding.
+ The Azure Cosmos DB trigger uses the [Azure Cosmos DB change feed](https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed) and exposes change feed items as JSON-serializable types. As a result, SDK types aren't supported for this trigger.

[blob-sdk-types]: ../articles/azure-functions/functions-bindings-storage-blob.md?tabs=isolated-process%2Cextensionv5&pivots=programming-language-csharp#binding-types
[cosmos-sdk-types]: ../articles/azure-functions/functions-bindings-cosmosdb-v2.md?tabs=isolated-process%2Cextensionv4&pivots=programming-language-csharp#binding-types
[tables-sdk-types]: ../articles/azure-functions/functions-bindings-storage-table.md?tabs=isolated-process%2Ctable-api&pivots=programming-language-csharp#binding-types
[eventgrid-sdk-types]: ../articles/azure-functions/functions-bindings-event-grid.md?tabs=isolated-process%2Cextensionv3&pivots=programming-language-csharp#binding-types
[queue-sdk-types]: ../articles/azure-functions/functions-bindings-storage-queue.md?tabs=isolated-process%2Cextensionv5&pivots=programming-language-csharp#binding-types
[eventhub-sdk-types]: ../articles/azure-functions/functions-bindings-event-hubs.md?tabs=isolated-process%2Cextensionv5&pivots=programming-language-csharp#binding-types
[servicebus-sdk-types]: ../articles/azure-functions/functions-bindings-service-bus.md?tabs=isolated-process%2Cextensionv5&pivots=programming-language-csharp#binding-types

For more information, see [SDK types](<../../04_Languages_and_Development/dotnet_isolated_process_guide/13_Bindings.md#sdk-types>) in the C# developer guide.

| Extension | Types | Support level | Samples |
| --- | --- | --- | --- |
| [Azure Blob Storage](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob) | `BlobClient`<br/>`ContainerClient`<br/>`StorageStreamDownloader` | Trigger: GA<br/>Input: GA | [Quickstart](https://github.com/Azure-Samples/azure-functions-blob-sdk-bindings-python)<br/>[`BlobClient`](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-blob/samples/blob_samples_blobclient/function_app.py)<br/>[`ContainerClient`](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-blob/samples/blob_samples_containerclient/function_app.py)<br/>[`StorageStreamDownloader`](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-blob/samples/blob_samples_storagestreamdownloader/function_app.py) |
| [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2) | `CosmosClient`<br/>`DatabaseProxy`<br/>`ContainerProxy` | Input: preview | [Quickstart](https://github.com/Azure-Samples/azure-functions-cosmosdb-sdk-bindings-python)<br/> [`ContainerProxy`](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-cosmosdb/samples/cosmosdb_samples_containerproxy/function_app.py)<br/>[`CosmosClient`](https://github.com/Azure/azure-functions-python-extensions/tree/dev/azurefunctions-extensions-bindings-cosmosdb/samples/cosmosdb_samples_cosmosclient/function_app.py)<br/>[`DatabaseProxy`](https://github.com/Azure/azure-functions-python-extensions/tree/dev/azurefunctions-extensions-bindings-cosmosdb/samples/cosmosdb_samples_databaseproxy/function_app.py) |
| [Azure Event Hubs](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs) | `EventData` | Trigger: preview | [Quickstart](https://github.com/Azure-Samples/azure-functions-eventhub-sdk-bindings-python)<br/> [`EventData`](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-eventhub/samples/eventhub_samples_eventdata/function_app.py) |
| [Azure Service Bus](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus) | `ServiceBusReceivedMessage` | Trigger: preview | [Quickstart](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-servicebus/samples/README.md)<br/> [`ServiceBusReceivedMessage`](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-servicebus/samples/servicebus_samples_single/function_app.py) |

Considerations for SDK types:

+ For output scenarios where you might use an SDK type, create and work with SDK clients directly instead of using an output binding.
+ The Azure Cosmos DB trigger uses the [Azure Cosmos DB change feed](https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed) and exposes change feed items as JSON-serializable types. As a result, SDK types aren't supported for this trigger.

SDK types are supported only when using the Python v2 programming model. For more information, see [SDK type bindings](<../../04_Languages_and_Development/functions_reference_python/_index.md>) in the Python developer guide.

| Extension | Types | Support level |
| ----- | ----- | ----- |
| [Azure Blob Storage](<../functions_bindings_storage_blob/_index.md>) | `BlobClient`<br/>`ContainerClient`<br/>`ReadableStream` | Preview |
| [Azure Service Bus](<../functions_bindings_service_bus/_index.md>) | `ServiceBusClient`<br/>`ServiceBusReceiver`<br/>`ServiceBusSender`<br/>`ServiceBusMessage` | Preview |

SDK types are supported only when using the Node v4 programming model. For more information, see [SDK types](#sdk-types) in the Node.js developer guide.

| Extension | Types | Support level |
| ----- | ----- | ----- |
| [Azure Blob Storage](<../functions_bindings_storage_blob/_index.md>) | `BlobClient`<br/>`BlobContainerClient` | Preview |

For more information, see [SDK types](<../../04_Languages_and_Development/functions_reference_java/_index.md>) in the Java developer guide.
>**Important**
>SDK types aren't currently supported for PowerShell apps.

Go supports SDK client injection for triggers that provide Azure SDK clients. During the public preview, Blob Storage triggers can receive an authenticated Azure SDK `*blob.Client` directly in the handler.

| Extension | Types | Support level |
| ----- | ----- | ----- |
| [Azure Blob Storage](<../functions_bindings_storage_blob/_index.md>) | `*blob.Client` | Preview |

For more information, see [Extension triggers](<../../04_Languages_and_Development/functions_reference_go/03_Triggers.md#extension-triggers>) in the Go developer reference.
