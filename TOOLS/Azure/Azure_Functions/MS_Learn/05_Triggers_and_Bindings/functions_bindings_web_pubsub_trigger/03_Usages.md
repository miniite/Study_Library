---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_web_pubsub_trigger/03_Usages"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-web-pubsub-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Web PubSub trigger binding for Azure Functions - Usages

[← Configuration](<02_Configuration.md>) · [overview ↑](<_index.md>) · section 3/3 of [Azure Web PubSub trigger binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to handle Azure Web PubSub client events from Azure Functions
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-web-pubsub-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-web-pubsub-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In C#, `WebPubSubEventRequest` is type recognized binding parameter, rest parameters are bound by parameter name. Check following table for available parameters and types.

In weakly typed language like JavaScript, `name` in `function.json` is used to bind the trigger object regarding following mapping table. And respect `dataType` in `function.json` to convert message accordingly when `name` is set to `data` as the binding object for trigger input. All the parameters can be read from `context.bindingData.<BindingName>` and is `JObject` converted.

| Binding Name | Binding Type | Description | Properties |
|---------|---------|---------|---------|
|request|`WebPubSubEventRequest`|Describes the upstream request|Property differs by different event types, including derived classes `ConnectEventRequest`, `MqttConnectEventRequest`, `ConnectedEventRequest`, `MqttConnectedEventRequest`, `UserEventRequest`, `DisconnectedEventRequest`, and `MqttDisconnectedEventRequest`. |
|connectionContext|`WebPubSubConnectionContext`|Common request information| EventType, EventName, Hub, ConnectionId, UserId, Headers, Origin, Signature, States |
|data|`BinaryData`,`string`,`Stream`,`byte[]`| Request message data from client in user `message` event | -|
|dataType|`WebPubSubDataType`| Request message dataType, which supports `binary`, `text`, `json` | -|
|claims|`IDictionary<string, string[]>`|User Claims in system `connect` request | -|
|query|`IDictionary<string, string[]>`|User query in system `connect` request | -|
|subprotocols|`IList<string>`|Available subprotocols in system `connect` request | -|
|clientCertificates|`IList<ClientCertificate>`|A list of certificate thumbprint from clients in system `connect` request|-|
|reason|`string`|Reason in system `disconnected` request|-|

> **Important**
> In C#, multiple types supported parameter __MUST__ be put in the first, i.e. `request` or `data` that other than the default `BinaryData` type to make the function binding correctly.

### Return response

`WebPubSubTrigger` respects customer returned response for synchronous events of `connect` and user event. Only matched response is sent back to service, otherwise, it's ignored. Besides, `WebPubSubTrigger` return object supports users to `SetState()` and `ClearStates()` to manage the metadata for the connection. And the extension merges the results from return value with the original ones from request `WebPubSubConnectionContext.States`. Value in existing key is overwrite and value in new key is added.

| Return Type | Description | Properties |
|---------|---------|---------|
|[`ConnectEventResponse`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.webpubsub.common.connecteventresponse)| Response for `connect` event | Groups, Roles, UserId, Subprotocol |
|[`UserEventResponse`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.webpubsub.common.usereventresponse)| Response for user event | DataType, Data |
|[`EventErrorResponse`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.webpubsub.common.eventerrorresponse)| Error response for the sync event | Code, ErrorMessage |
|[`*WebPubSubEventResponse`](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.webpubsub.common.webpubsubeventresponse)| Base response type of the supported ones used for uncertain return cases | - |
