---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_event_iot_trigger/07_Connections"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure IoT Hub trigger for Azure Functions - Connections

[← Event metadata](<06_Event_metadata.md>) · [overview ↑](<_index.md>) · section 7/7 of [Azure IoT Hub trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn to respond to events sent to an IoT hub event stream in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `connection` property references environment configuration that contains the name of an application setting with a connection string. You get this connection string by selecting the **Connection Information** button for the [namespace](https://learn.microsoft.com/en-us/azure/azure-functions/../event-hubs/event-hubs-create#create-an-event-hubs-namespace). The connection string must be for an Event Hubs namespace, not the event hub itself.

The connection string must have at least **read** permissions to activate the function. 

Store this connection string in an application setting with a name that matches the value you specify in the `connection` property of the binding configuration.

> **Note**
> The IoT Hub trigger doesn't support identity-based connections. If you need to use managed identities end-to-end, you can instead use IoT Hub Routing to send data to an event hub you control. In that way, outbound routing can be authenticated by using managed identity and the event is read [from that event hub using managed identity](<../functions_bindings_event_hubs_trigger/07_Connections.md#connections>).

## host.json properties

The [host.json](<../../11_Reference/functions_host_json/04_customHandler.md#eventhub>) file contains settings that control Event Hubs trigger behavior. See the [host.json settings](<../functions_bindings_event_iot/05_host_json_settings.md#hostjson-settings>) section for details regarding available settings.

## Next steps

- [Write events to an event stream (Output binding)](<../functions_bindings_event_hubs_output/_index.md>)
