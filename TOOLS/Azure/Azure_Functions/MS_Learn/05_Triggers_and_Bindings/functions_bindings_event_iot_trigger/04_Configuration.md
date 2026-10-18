---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_iot_trigger/04_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure IoT Hub trigger for Azure Functions - Configuration

[← Annotations](<03_Annotations.md>) · [Usage →](<05_Usage.md>) · section 4/7 of [Azure IoT Hub trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn to respond to events sent to an IoT hub event stream in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Python v1 programming model._

**Model v4**

The following table explains the properties that you can set on the `options` object passed to the `app.eventHub()` method.

| Property | Description |
|---------|-----------------------|
|**eventHubName** | The name of the event hub. When the event hub name is also present in the connection string, that value overrides this property at runtime. Can be referenced via [app settings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns#binding-expressions---app-settings) `%eventHubName%` |
|**consumerGroup** |An optional property that sets the [consumer group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-hubs/event-hubs-features#event-consumers) used to subscribe to events in the hub. If omitted, the `$Default` consumer group is used. |
|**cardinality** | Set to `many` in order to enable batching. If omitted or set to `one`, a single message is passed to the function.|
|**connection** | The name of an app setting or setting collection that specifies how to connect to Event Hubs. See [Connections](#connections).|

**Model v3**

The following table explains the binding configuration properties that you set in the *function.json* file.

| Property | Description |
|---------|-----------------------|
|**type** |  Must be set to `eventHubTrigger`. This property is set automatically when you create the trigger in the Azure portal.|
|**direction** |  Must be set to `in`. This property is set automatically when you create the trigger in the Azure portal. |
|**name** |  The name of the variable that represents the event item in function code. |
|**eventHubName** | The name of the event hub. When the event hub name is also present in the connection string, that value overrides this property at runtime. Can be referenced via [app settings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns#binding-expressions---app-settings) `%eventHubName%` |
|**consumerGroup** |An optional property that sets the [consumer group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-hubs/event-hubs-features#event-consumers) used to subscribe to events in the hub. If omitted, the `$Default` consumer group is used. |
|**cardinality** | Set to `many` in order to enable batching. If omitted or set to `one`, a single message is passed to the function.|
|**connection** | The name of an app setting or setting collection that specifies how to connect to Event Hubs. See [Connections](#connections).|

---

The following table explains the trigger configuration properties that you set in the *function.json* file.

|function.json property | Description|
|---------|----------------------|
|**type** |  Must be set to `eventHubTrigger`. This property is set automatically when you create the trigger in the Azure portal.|
|**direction** |  Must be set to `in`. This property is set automatically when you create the trigger in the Azure portal. |
|**name** |  The name of the variable that represents the event item in function code. |
|**eventHubName** | The name of the event hub. When the event hub name is also present in the connection string, that value overrides this property at runtime. Can be referenced via [app settings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns#binding-expressions---app-settings) `%eventHubName%` |
|**consumerGroup** |An optional property that sets the [consumer group](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/event-hubs/event-hubs-features#event-consumers) used to subscribe to events in the hub. If omitted, the `$Default` consumer group is used. |
|**cardinality** | Set to `many` in order to enable batching. If omitted or set to `one`, a single message is passed to the function.|
|**connection** | The name of an app setting or setting collection that specifies how to connect to Event Hubs. See [Connections](#connections).|
|**dataType** | An optional property that sets the type of the trigger input. Choose `string` or `binary` if the input is not valid JSON. | 

When you're developing locally, add your application settings in the [local.settings.json file](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-settings-file) in the `Values` collection.
