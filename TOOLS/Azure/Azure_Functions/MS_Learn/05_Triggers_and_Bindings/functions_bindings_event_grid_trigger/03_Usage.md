---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_grid_trigger/03_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Grid trigger for Azure Functions - Usage

[← Attributes](<02_Attributes.md>) · [Event schema →](<04_Event_schema.md>) · section 3/4 of [Azure Event Grid trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn to run code when Event Grid events in Azure Functions are dispatched.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Event Grid trigger uses a webhook HTTP request, which can be configured using the same [*host.json* settings as the HTTP Trigger](<../functions_bindings_http_webhook.md#hostjson-settings>).

The parameter type supported by the Event Grid trigger depends on the extension package version and the C# modality used.

**Extension v3.x**

In-process C# class library functions supports the following types:

+ [Azure.Messaging.CloudEvent][CloudEvent]
+ [Azure.Messaging.EventGrid][EventGridEvent2]
+ [Newtonsoft.Json.Linq.JObject][JObject]
+ [System.String][String]

**Extension v2.x**

In-process C# class library functions supports the following types:

+ [Microsoft.Azure.EventGrid.Models.EventGridEvent][EventGridEvent]
+ [Newtonsoft.Json.Linq.JObject][JObject]
+ [System.String][String]

**Extension v3.x**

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

**Extension v2.x**

Requires you to define a custom type, or use a string. See the [Example section](#example) for examples of using a custom parameter type.

---

The Event Grid event instance is available via the parameter associated to the `EventGridTrigger` attribute, typed as an `EventSchema`. 
The Event Grid instance is available via the parameter configured in the *function.json* file's `name` property.
The Event Grid instance is available via the parameter configured in the *function.json* file's `name` property, typed as `func.EventGridEvent`.
