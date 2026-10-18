---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_queue/03_Binding_types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Queue storage trigger and bindings for Azure Functions overview - Binding types

[← Install bundle](<02_Install_bundle.md>) · [host.json settings →](<04_host_json_settings.md>) · section 3/4 of [Azure Queue storage trigger and bindings for Azure Functions overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Understand how to use the Azure Queue storage trigger and output binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The binding types supported for .NET depend on both the extension version and C# execution mode, which can be one of the following: 
   
**Isolated worker model**

An isolated worker process class library compiled C# function runs in a process isolated from the runtime.  
   
**In-process model**

An in-process class library is a compiled C# function runs in the same process as the Functions runtime.
 
---

Choose a version to see binding type details for the mode and version.

**Extension 5.x+**

The Azure Queues extension supports parameter types according to the table below.

 Binding scenario | Parameter types |
|-|-|
| Queue trigger | [QueueMessage]<br/>JSON serializable types<sup>1</sup><br/>`string`<br/>`byte[]`<br/>[BinaryData] |
| Queue output (single message)  | [QueueMessage]<br/>JSON serializable types<sup>1</sup><br/>`string`<br/>`byte[]`<br/>[BinaryData] |
| Queue output (multiple messages)  | [QueueClient]<br/>`ICollector<T>` or `IAsyncCollector<T>` where `T` is one of the single message types |

<sup>1</sup> Messages containing JSON data can be deserialized into known plain-old CLR object (POCO) types.

**Extensions 3.x and 4.x**

Earlier versions of the extension exposed types from the now deprecated [Microsoft.Azure.Storage.Queues] namespace. Newer types from [Azure.Storage.Queues] are exclusive to **Extension 5.x+**.

This version of the extension supports parameter types according to the table below.

 Binding scenario | Parameter types |
|-|-|
| Queue trigger | [CloudQueueMessage]<br/>JSON serializable types<sup>1</sup><br/>`string`<br/>`byte[]` |
| Queue output  | [CloudQueueMessage]<br/>JSON serializable types<sup>1</sup><br/>`string`<br/>`byte[]`<br/>[CloudQueue] |

<sup>1</sup> Messages containing JSON data can be deserialized into known plain-old CLR object (POCO) types.

**Extension 5.x+**

The isolated worker process supports parameter types according to the tables below. Support for binding to types from [Azure.Storage.Queues] is in preview.

**Queue trigger**

The queue trigger can bind to the following types:

| Type | Description |
| --- | --- |
| `string` | The message content as a string. Use when the message is simple text.. |
| `byte[]` | The bytes of the message. |
| JSON serializable types | When a queue message contains JSON data, Functions tries to deserialize the JSON data into a plain-old CLR object (POCO) type. |
| [QueueMessage]<sup>1</sup>| The message. |
| [BinaryData]<sup>1</sup>| The bytes of the message. |

<sup>1</sup> To use these types, you need to reference [Microsoft.Azure.Functions.Worker.Extensions.Storage.Queues 5.2.0 or later](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Storage.Queues/5.2.0) and the [common dependencies for SDK type bindings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#sdk-types).

[QueueMessage]: /dotnet/api/azure.storage.queues.models.queuemessage
[BinaryData]: /dotnet/api/system.binarydata

**Queue output binding**

When you want the function to write a single message, the queue output binding can bind to the following types:

| Type | Description |
| --- | --- |
| `string` | The message content as a string. Use when the message is simple text. |
| `byte[]` | The bytes of the message. |
| JSON serializable types | An object representing the content of a JSON message. Functions tries to serialize a plain-old CLR object (POCO) type into JSON data. |

When you want the function to write multiple messages, the queue output binding can bind to the following types:

| Type | Description |
| --- | --- |
| `T[]` where `T` is one of the single message types | An array containing content for multiple messages. Each entry represents one message. | 

For other output scenarios, create and use a [QueueClient] with other types from [Azure.Storage.Queues] directly. See [Register Azure clients](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#register-azure-clients) for an example of using dependency injection to create a client type from the Azure SDK.

[Azure.Storage.Queues]: /dotnet/api/azure.storage.queues
[QueueClient]: /dotnet/api/azure.storage.queues.queueclient

**Extension 4.x**

Earlier versions of extensions in the isolated worker process only support binding to string types. Additional options are available to the **Extension 5.x**.

---

[QueueMessage]: /dotnet/api/azure.storage.queues.models.queuemessage
[QueueClient]: /dotnet/api/azure.storage.queues.queueclient
[BinaryData]: /dotnet/api/system.binarydata

[CloudQueueMessage]: /dotnet/api/microsoft.azure.storage.queue.cloudqueuemessage
[CloudQueue]: /dotnet/api/microsoft.azure.storage.queue.cloudqueue
