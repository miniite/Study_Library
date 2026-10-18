---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_web_pubsub_trigger/02_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-web-pubsub-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Web PubSub trigger binding for Azure Functions - Configuration

[← Example](<01_Example.md>) · [Usages →](<03_Usages.md>) · section 2/3 of [Azure Web PubSub trigger binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to handle Azure Web PubSub client events from Azure Functions
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-web-pubsub-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-web-pubsub-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains the binding configuration properties that you set in the *function.json* file.

| function.json property | Attribute property | Description |
|---------|---------|---------|
| **type** | n/a |Required - must be set to `webPubSubTrigger`. |
| **direction** | n/a | Required - must be set to `in`. |
| **name** | n/a | Required - the variable name used in function code for the parameter that receives the event data. |
| **hub** | Hub | Required - the value must be set to the name of the Web PubSub hub for the function to be triggered. We support set the value in attribute as higher priority, or it can be set in app settings as a global value. |
| **eventType** | WebPubSubEventType | Required - the value must be set as the event type of messages for the function to be triggered. The value should be either `user` or `system`. |
| **eventName** | EventName | Required - the value must be set as the event of messages for the function to be triggered. </br> </br> For `system` event type, the event name should be in `connect`, `connected`, `disconnected`. </br> </br> For user-defined subprotocols, the event name is `message`. </br> </br> For system supported subprotocol `json.webpubsub.azure.v1.`, the event name is user-defined event name. |
| **clientProtocols** | ClientProtocols | Optional - specifies which client protocol can trigger the Web PubSub trigger functions. </br> </br> The following case-insensitive values are valid: </br> `all`: Accepts all client protocols. Default value. </br>`webPubSub`: Accepts only Web PubSub protocols. </br>`mqtt`: Accepts only MQTT protocols. |
| **connections** | Connections | Optional - An array of app setting names or setting collection prefixes that identify the upstream Azure Web PubSub service connections. These values are used for abuse protection and signature validation. When not specified, falls back to the global `WebPubSubConnectionString` app setting. When neither is configured, validation is skipped and all requests are accepted.<br> Example: `["CustomWebPubSubConnection1", "CustomWebPubSubConnection2"]` </br> |

> **Important**
> For optimal security, your function app should use managed identities when connecting to the Web PubSub service instead of using a connection string, which contains a shared secret key. For more information, see [Authorize a managed identity request by using Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-web-pubsub/howto-authorize-from-managed-identity).
