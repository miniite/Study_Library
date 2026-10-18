---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_grid_output/06_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Grid output binding for Azure Functions - Usage

[← Configuration](<05_Configuration.md>) · [Connections →](<07_Connections.md>) · section 6/7 of [Azure Event Grid output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn to send an Event Grid event in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The parameter type supported by the Event Grid output binding depends on the extension package version and the C# modality used.

**Extension v3.x**

In-process C# class library functions supports the following types:

+ [Azure.Messaging.CloudEvent][CloudEvent]
+ [Azure.Messaging.EventGrid.EventGridEvent][EventGridEvent2]
+ [Newtonsoft.Json.Linq.JObject][JObject]
+ [System.String][String]

Send messages by using a method parameter such as `out EventGridEvent paramName`. 
To write multiple messages, you can instead use `ICollector<EventGridEvent>` or `IAsyncCollector<EventGridEvent>`.

**Extension v2.x**

In-process C# class library functions supports the following types:

+ [Microsoft.Azure.EventGrid.Models.EventGridEvent][EventGridEvent]
+ [Newtonsoft.Json.Linq.JObject][JObject]
+ [System.String][String]

Send messages by using a method parameter such as `out EventGridEvent paramName`. 
To write multiple messages, you can instead use `ICollector<EventGridEvent>` or `IAsyncCollector<EventGridEvent>`.

**Extension v3.x**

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

Requires you to define a custom type, or use a string. See the [Example section](#example) for examples of using a custom parameter type.

---

Send individual messages by calling a method parameter such as `out EventGridOutput paramName`, and write multiple messages with `ICollector<EventGridOutput>`.

**Model v4**

Access the output message by returning the value directly or using `context.extraOutputs.set()`.

**Model v3**

Access the output event by using `context.bindings.<name>` where `<name>` is the value specified in the `name` property of *function.json*.

---

Access the output event by using the `Push-OutputBinding` cmdlet to send an event to the Event Grid output binding.

There are two options for outputting an Event Grid message from a function:
- **Return value**: Set the `name` property in *function.json* to `$return`. With this configuration, the function's return value is persisted as an Event Grid message.
- **Imperative**: Pass a value to the [set](https://learn.microsoft.com/en-us/python/api/azure-functions/azure.functions.out#set-val--t-----none) method of the parameter declared as an [Out](https://learn.microsoft.com/en-us/python/api/azure-functions/azure.functions.out) type. The value passed to `set` is persisted as an Event Grid message.

The output function parameter must be defined as `func.Out[str]`, `func.Out[bytes]`, `func.Out[func.EventGridOutputEvent]`, or `func.Out[List[func.EventGridOutputEvent]]`. Refer to the [output example](#example) for details.
