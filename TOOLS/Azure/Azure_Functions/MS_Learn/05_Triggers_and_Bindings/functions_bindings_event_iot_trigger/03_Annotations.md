---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_iot_trigger/03_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure IoT Hub trigger for Azure Functions - Annotations

[← Attributes](<02_Attributes.md>) · [Configuration →](<04_Configuration.md>) · section 3/7 of [Azure IoT Hub trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn to respond to events sent to an IoT hub event stream in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), use the [EventHubTrigger](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhubtrigger) annotation, which supports the following settings:

+ [name](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhuboutput.name)
+ [dataType](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhuboutput.datatype)
+ [eventHubName](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhuboutput.eventhubname)
+ [connection](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhuboutput.connection)
+ [cardinality](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhubtrigger.cardinality)
+ [consumerGroup](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhubtrigger.consumergroup)
