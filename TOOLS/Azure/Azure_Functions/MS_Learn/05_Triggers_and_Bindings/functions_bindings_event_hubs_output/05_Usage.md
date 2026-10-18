---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_hubs_output/05_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Hubs output binding for Azure Functions - Usage

[← Configuration](<04_Configuration.md>) · [Connections →](<06_Connections.md>) · section 5/6 of [Azure Event Hubs output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn to write messages to Azure Event Hubs streams using Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The parameter type supported by the Event Hubs output binding depends on the extension package version and the C# modality used.

**Extension v5.x+**

In-process C# class library functions supports the following types:

+ [Azure.Messaging.EventHubs.EventData](https://learn.microsoft.com/en-us/dotnet/api/azure.messaging.eventhubs.eventdata)
+ String
+ Byte array
+ Plain-old CLR object (POCO)

This version of [EventData](https://learn.microsoft.com/en-us/dotnet/api/azure.messaging.eventhubs.eventdata) drops support for the legacy `Body` type in favor of [EventBody](https://learn.microsoft.com/en-us/dotnet/api/azure.messaging.eventhubs.eventdata.eventbody).

Send messages by using a method parameter such as `out string paramName`. To write multiple messages, you can use `ICollector<EventData>` or `IAsyncCollector<EventData>` in place of `out string`.  Partition keys may only be used with `IAsyncCollector<EventData>`.

**Extension v3.x+**

In-process C# class library functions supports the following types:

+ [Microsoft.Azure.EventHubs.EventData](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.eventhubs.eventdata)
+ String
+ Byte array
+ Plain-old CLR object (POCO)

Send messages by using a method parameter such as `out string paramName`. To write multiple messages, you can use `ICollector<string>` or `IAsyncCollector<string>` in place of `out string`.

**Extension v5.x+**

When you want the function to write a single event, the Event Hubs output binding can bind to the following types:

| Type | Description |
| --- | --- |
| `string` | The event as a string. Use when the event is simple text. |
| `byte[]` | The bytes of the event. |
| JSON serializable types | An object representing the event. Functions tries to serialize a plain-old CLR object (POCO) type into JSON data. |

When you want the function to write multiple events, the Event Hubs output binding can bind to the following types:

| Type | Description |
| --- | --- |
| `T[]` where `T` is one of the single event types | An array containing multiple events. Each entry represents one event. | 

For other output scenarios, create and use an [EventHubProducerClient] with other types from [Azure.Messaging.EventHubs] directly. See [Register Azure clients](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#register-azure-clients) for an example of using dependency injection to create a client type from the Azure SDK.

[Azure.Messaging.EventHubs]: /dotnet/api/azure.messaging.eventhubs
[EventHubProducerClient]: /dotnet/api/azure.messaging.eventhubs.producer.eventhubproducerclient

**Extension v3.x+**

Requires you to define a custom type, or use a string. Additional options are available in **Extension v5.x+**.

---

There are two options for outputting an Event Hubs message from a function by using the [EventHubOutput](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhuboutput) annotation:

- **Return value**: By applying the annotation to the function itself, the return value of the function is persisted as an Event Hubs message.

- **Imperative**: To explicitly set the message value, apply the annotation to a specific parameter of the type [`OutputBinding<T>`](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.OutputBinding), where `T` is a POJO or any native Java type. With this configuration, passing a value to the `setValue` method persists the value as an Event Hubs message.
 
Complete PowerShell examples are pending.

**Model v4**

Access the output message by returning the value directly or using `context.extraOutputs.set()`.

**Model v3**

Access the output event by using `context.bindings.<name>` where `<name>` is the value specified in the `name` property of *function.json*.

---

There are two options for outputting an Event Hubs message from a function:

- **Return value**: Set the `name` property in *function.json* to `$return`. With this configuration, the function's return value is persisted as an Event Hubs message.

- **Imperative**: Pass a value to the [set](https://learn.microsoft.com/en-us/python/api/azure-functions/azure.functions.out#set-val--t-----none) method of the parameter declared as an [Out](https://learn.microsoft.com/en-us/python/api/azure-functions/azure.functions.out) type. The value passed to `set` is persisted as an Event Hubs message.

The output function parameter must be defined as `func.Out[func.EventHubEvent]` or `func.Out[List[func.EventHubEvent]]`. Refer to the [output example](#example) for details.
