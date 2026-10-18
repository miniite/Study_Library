---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_iot_trigger/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure IoT Hub trigger for Azure Functions - Attributes

[← Example](<01_Example.md>) · [Annotations →](<03_Annotations.md>) · section 2/7 of [Azure IoT Hub trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn to respond to events sent to an IoT hub event stream in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both [in-process](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library) and [isolated worker process](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide) C# libraries use attributes to configure the trigger. C# script instead uses a function.json configuration file as described in the [C# scripting guide](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-csharp#event-hubs-trigger).

**Isolated worker model**

Use the `EventHubTriggerAttribute` to define a trigger on an event hub, which supports the following properties.

| Parameters | Description|
|---------|----------------------|
|**EventHubName** | The name of the event hub. When the event hub name is also present in the connection string, that value overrides this property at runtime. Can be referenced in [app settings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns#binding-expressions---app-settings), like `%eventHubName%` |
|**ConsumerGroup** | An optional property that sets the [consumer group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-hubs/event-hubs-features#event-consumers) used to subscribe to events in the hub. When omitted, the `$Default` consumer group is used. |
|**Connection** | The name of an app setting or setting collection that specifies how to connect to Event Hubs. To learn more, see [Connections](#connections).|

**In-process model**

In [C# class libraries](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-dotnet-class-library), use the [EventHubTriggerAttribute], which supports the following properties.

| Parameters | Description|
|---------|----------------------|
|**EventHubName** | The name of the event hub. When the event hub name is also present in the connection string, that value overrides this property at runtime. Can be referenced in [app settings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns#binding-expressions---app-settings), like `%eventHubName%` |
|**ConsumerGroup** | An optional property that sets the [consumer group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-hubs/event-hubs-features#event-consumers) used to subscribe to events in the hub. When omitted, the `$Default` consumer group is used. |
|**Connection** | The name of an app setting or setting collection that specifies how to connect to Event Hubs. To learn more, see [Connections](#connections).|

---

## Decorators

_Applies only to the Python v2 programming model._

For Python v2 functions defined using a decorator, the following properties on the `event_hub_message_trigger`:

| Property    | Description |
|-------------|-----------------------------|
|`arg_name` | The name of the variable that represents the event item in function code. |
|`event_hub_name`  | The name of the event hub. When the event hub name is also present in the connection string, that value overrides this property at runtime. |
|`connection`  | The name of an app setting or setting collection that specifies how to connect to Event Hubs. See [Connections](#connections). |

For Python functions defined by using *function.json*, see the [Configuration](#configuration) section.
