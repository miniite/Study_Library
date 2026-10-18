---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_grid/03_Binding_types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Grid bindings for Azure Functions - Binding types

[← Install bundle](<02_Install_bundle.md>) · [Next steps →](<04_Next_steps.md>) · section 3/4 of [Azure Event Grid bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Understand how to handle Event Grid events in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The binding types supported for .NET depend on both the extension version and C# execution mode, which can be one of the following: 
   
**Isolated worker model**

An isolated worker process class library compiled C# function runs in a process isolated from the runtime.  

**In-process model**

An in-process class library is a compiled C# function runs in the same process as the Functions runtime.
 
---

Choose a version to see binding type details for the mode and version.

**Extension v3.x**

The Event Grid extension supports parameter types according to the table below.

| Binding | Parameter types |
|-|-|
| Event Grid trigger | [CloudEvent]<br/>[EventGridEvent]<br/>[BinaryData]<br/>[Newtonsoft.Json.Linq.JObject][JObject]<br/>`string` |
| Event Grid output (single event) | [CloudEvent]<br/>[EventGridEvent]<br/>[BinaryData]<br/>[Newtonsoft.Json.Linq.JObject][JObject]<br/>`string` |
| Event Grid output (multiple events) | `ICollector<T>` or `IAsyncCollector<T>` where `T` is one of the single event types |

**Extension v2.x**

This version of the extension supports parameter types according to the table below. It doesn't support for the [CloudEvents schema], which is exclusive to **Extension v3.x**.

| Binding | Parameter types |
|-|-|
| Event Grid trigger | [Microsoft.Azure.EventGrid.Models.EventGridEvent]<br/>[Newtonsoft.Json.Linq.JObject][JObject]<br/>`string` |
| Event Grid output | [Microsoft.Azure.EventGrid.Models.EventGridEvent]<br/>[Newtonsoft.Json.Linq.JObject][JObject]<br/>`string` |

**Extension v3.x**

The isolated worker process supports parameter types according to the tables below. Support for binding to `Stream`, and to types from [Azure.Messaging] is in preview.

**Event Grid trigger**

When you want the function to process a single event, the Event Grid trigger can bind to the following types:

| Type | Description |
| --- | --- |
| JSON serializable types | Functions tries to deserialize the JSON data of the event into a plain-old CLR object (POCO) type. |
| `string` | The event as a string. |
| [BinaryData]<sup>1</sup> | The bytes of the event message. |
| [CloudEvent]<sup>1</sup> | The event object. Use when Event Grid is configured to deliver using the CloudEvents schema. |
| [EventGridEvent]<sup>1</sup> | The event object. Use when Event Grid is configured to deliver using the Event Grid schema. |

When you want the function to process a batch of events, the Event Grid trigger can bind to the following types:

| Type | Description |
| --- | --- |
| `CloudEvent[]`<sup>1</sup>,<br/>`EventGridEvent[]`<sup>1</sup>,<br/>`string[]`,<br/>`BinaryData[]`<sup>1</sup> | An array of events from the batch. Each entry represents one event. | 

<sup>1</sup> To use these types, you need to reference [Microsoft.Azure.Functions.Worker.Extensions.EventGrid 3.3.0 or later](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.EventGrid/3.3.0) and the [common dependencies for SDK type bindings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#sdk-types).

[CloudEvent]: /dotnet/api/azure.messaging.cloudevent
[EventGridEvent]: /dotnet/api/azure.messaging.eventgrid.eventgridevent
[BinaryData]: /dotnet/api/system.binarydata

**Event Grid output binding**

When you want the function to write a single event, the Event Grid output binding can bind to the following types:

| Type | Description |
| --- | --- |
| `string` | The event as a string. |
| `byte[]` | The bytes of the event message. |
| JSON serializable types | An object representing a JSON event. Functions tries to serialize a plain-old CLR object (POCO) type into JSON data. |

When you want the function to write multiple events, the Event Grid output binding can bind to the following types:

| Type | Description |
| --- | --- |
| `T[]` where `T` is one of the single event types | An array containing multiple events. Each entry represents one event. |

For other output scenarios, create and use an [EventGridPublisherClient] with other types from [Azure.Messaging.EventGrid] directly. See [Register Azure clients](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#register-azure-clients) for an example of using dependency injection to create a client type from the Azure SDK.

[Azure.Messaging.EventGrid]: /dotnet/api/azure.messaging.eventgrid
[EventGridPublisherClient]: /dotnet/api/azure.messaging.eventgrid.eventgridpublisherclient

**Extension v2.x**

Earlier versions of this extension in the isolated worker process only support binding to strings and plain-old CLR object (POCO) types. Additional options are available to **Extension v3.x**.

---

[CloudEvent]: /dotnet/api/azure.messaging.cloudevent
[EventGridEvent]: /dotnet/api/azure.messaging.eventgrid.eventgridevent
[BinaryData]: /dotnet/api/system.binarydata

[JObject]: https://www.newtonsoft.com/json/help/html/t_newtonsoft_json_linq_jobject.htm
[Microsoft.Azure.EventGrid.Models.EventGridEvent]: /dotnet/api/microsoft.azure.eventgrid.models.eventgridevent
[upgrade your application to Functions 4.x]: ./migrate-version-1-version-4.md

## host.json settings

The Event Grid trigger uses a webhook HTTP request, which can be configured using the same [*host.json* settings as the HTTP Trigger](<../functions_bindings_http_webhook.md#hostjson-settings>).
