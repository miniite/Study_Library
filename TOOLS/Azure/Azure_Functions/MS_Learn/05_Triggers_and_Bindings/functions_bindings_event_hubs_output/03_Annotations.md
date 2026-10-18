---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_hubs_output/03_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Hubs output binding for Azure Functions - Annotations

[← Attributes](<02_Attributes.md>) · [Configuration →](<04_Configuration.md>) · section 3/6 of [Azure Event Hubs output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn to write messages to Azure Event Hubs streams using Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), use the [EventHubOutput](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhuboutput) annotation on parameters whose value would be published to Event Hubs. The following settings are supported on the annotation:

+ [name](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhuboutput.name)
+ [dataType](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhuboutput.datatype)
+ [eventHubName](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhuboutput.eventhubname)
+ [connection](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.eventhuboutput.connection)
