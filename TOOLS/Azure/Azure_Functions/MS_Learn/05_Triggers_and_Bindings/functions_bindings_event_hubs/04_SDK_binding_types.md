---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_hubs/04_SDK_binding_types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Event Hubs trigger and bindings for Azure Functions - SDK binding types

[← Binding types](<03_Binding_types.md>) · [host.json settings →](<05_host_json_settings.md>) · section 4/6 of [Azure Event Hubs trigger and bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn to use Azure Event Hubs trigger and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SDK types for Azure Event Hubs are in preview. To get started with SDK types for Event Hubs in Python, see the [Python SDK bindings for Event Hubs sample](https://github.com/Azure-Samples/azure-functions-eventhub-sdk-bindings-python).
> **Important**
> Using SDK type bindings requires the [Python v2 programming model](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-reference-python#sdk-type-bindings).

---
| Binding          | Parameter types | Samples                                                                                                                                                                           |
|------------------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| EventHub trigger | [EventData]     | [`EventData`](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-eventhub/samples/eventhub_samples_eventdata/function_app.py) |

---

[EventData]: /python/api/azure-eventhub/azure.eventhub.eventdata
