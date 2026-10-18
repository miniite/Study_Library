---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_service_bus/03_Binding_types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Service Bus bindings for Azure Functions - Binding types

[← Install bundle](<02_Install_bundle.md>) · [SDK Binding Types →](<04_SDK_Binding_Types.md>) · section 3/6 of [Azure Service Bus bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn to send Azure Service Bus triggers and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The binding types supported for .NET depend on both the extension version and C# execution mode, which can be one of the following:
   
**Isolated worker model**

An isolated worker process class library compiled C# function runs in a process isolated from the runtime.

**In-process class library**

An in-process class library is a compiled C# function runs in the same process as the Functions runtime.
 
---

Choose a version to see binding type details for the mode and version.

**Extension 5.x+**

The Service Bus extension supports parameter types according to the table below.

| Binding scenario | Parameter types |
|-|-|
| Service Bus trigger (single message)| [ServiceBusReceivedMessage]<br/>`string`<br/>`byte[]`<br/>JSON serializable types<sup>1</sup> |
| Service Bus trigger (message batch) | `ServiceBusReceivedMessage[]`<br/>`string[]` |
| Service Bus trigger advanced scenarios<sup>2</sup> | [ServiceBusClient]<br/>[ServiceBusMessageActions]<br/>[ServiceBusSessionMessageActions]<br/>[ServiceBusReceiveActions]<br/> |
| Service Bus output (single message) | [ServiceBusMessage]<br/>`string`<br/>`byte[]`<br/>JSON serializable types<sup>1</sup> |
| Service Bus output (multiple messages) | `ICollector<T>` or `IAsyncCollector<T>` where `T` is one of the single message types<br/>[ServiceBusSender] |

<sup>1</sup> Messages containing JSON data can be deserialized into known plain-old CLR object (POCO) types.

<sup>2</sup> Advanced scenarios include message settlement, sessions, and transactions. These types are available as separate parameters in addition to the normal trigger parameter.

**Extension 4.x and earlier**

Earlier versions of the extension expose types from the retired [Microsoft.Azure.ServiceBus] library. Use **Extension 5.x+** for types from the supported [Azure.Messaging.ServiceBus] library. To update an existing function app, see [Migrate from Service Bus extension version 4.x to version 5.x](<../migrate_service_bus_version_4_version_5.md>).

> **Important**
> The Azure Service Bus libraries `WindowsAzure.ServiceBus`, `Microsoft.Azure.ServiceBus`, and `com.microsoft.azure.servicebus` were retired on September 30, 2026. They no longer receive official support or updates from Microsoft. Applications can continue to use these libraries with AMQP, but migrate to a supported library to receive security updates and bug fixes.
>
> For Service Bus, migrate to `Azure.Messaging.ServiceBus` for .NET or `com.azure:azure-messaging-servicebus` for Java. See the migration guides for [WindowsAzure.ServiceBus](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/servicebus/Azure.Messaging.ServiceBus/MigrationGuide_WindowsAzureServiceBus.md), [Microsoft.Azure.ServiceBus](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/servicebus/Azure.Messaging.ServiceBus/MigrationGuide.md), and [com.microsoft.azure:azure-servicebus](https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/servicebus/azure-messaging-servicebus/migration-guide.md).
>
> The Service Bus Messaging Protocol (SBMP) was also retired on September 30, 2026. Use AMQP for Service Bus messaging. Support for `WindowsAzure.ServiceBus` with Azure WCF Relay continues until further notice. For details, see the [retirement announcement](https://techcommunity.microsoft.com/blog/messagingonazureblog/some-azure-service-bus-sdk-libraries-will-be-retired-on-30-september-2026%E2%80%94migrat/3917853).

This version of the extension supports parameter types according to the table below.

The Service Bus extension supports parameter types according to the table below.

| Binding scenario | Parameter types |
|-|-|
| Service Bus trigger (single message)| [Microsoft.Azure.ServiceBus.Message]<br/>`string`<br/>`byte[]`<br/>JSON serializable types<sup>1</sup> |
| Service Bus trigger (message batch) | `ServiceBusReceivedMessage[]`<br/>`string[]` |
| Service Bus trigger advanced scenarios<sup>2</sup> | [IMessageReceiver]<br/>[MessageReceiver]<br/>[IMessageSession]<br/> |
| Service Bus output (single message) | [Message]<br/>`string`<br/>`byte[]`<br/>JSON serializable types<sup>1</sup> |
| Service Bus output (multiple messages) | `ICollector<T>` or `IAsyncCollector<T>` where `T` is one of the single message types<br/>[MessageSender]|

<sup>1</sup> Messages containing JSON data can be deserialized into known plain-old CLR object (POCO) types.

<sup>2</sup> Advanced scenarios include message settlement, sessions, and transactions. These types are available as separate parameters in addition to the normal trigger parameter.

**Extension 5.x+**

The isolated worker process supports parameter types according to the tables below.

**Service Bus trigger**

When you want the function to process a single message, the Service Bus trigger can bind to the following types:

| Type | Description |
| --- | --- |
| `string` | The message as a string. Use when the message is simple text. |
| `byte[]` | The bytes of the message. |
| JSON serializable types | When an event contains JSON data, Functions tries to deserialize the JSON data into a plain-old CLR object (POCO) type. |
| [ServiceBusReceivedMessage]<sup>1</sup> | The message object.<br/><br/>When binding to `ServiceBusReceivedMessage`, you can optionally also include a parameter of type [ServiceBusMessageActions]<sup>1,2</sup> to perform [message settlement] actions.|

When you want the function to process a batch of messages, the Service Bus trigger can bind to the following types:

| Type | Description |
| --- | --- |
| `T[]` where `T` is one of the single message types  | An array of events from the batch. Each entry represents one event.<br/><br/>When binding to `ServiceBusReceivedMessage[]`, you can optionally also include a parameter of type [ServiceBusMessageActions]<sup>1,2</sup> to perform [message settlement] actions.|

<sup>1</sup> To use these types, you need to reference [Microsoft.Azure.Functions.Worker.Extensions.ServiceBus 5.14.1 or later](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.ServiceBus/5.14.1) and the [common dependencies for SDK type bindings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#sdk-types).

<sup>2</sup> When using `ServiceBusMessageActions`, set the [`AutoCompleteMessages` property of the trigger attribute](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus-trigger#attributes) to `false`. This prevents the runtime from attempting to complete messages after a successful function invocation.

[ServiceBusReceivedMessage]: /dotnet/api/azure.messaging.servicebus.servicebusreceivedmessage
[ServiceBusMessageActions]: https://github.com/Azure/azure-functions-dotnet-worker/blob/main/extensions/Worker.Extensions.ServiceBus/src/ServiceBusMessageActions.cs
[message settlement]: ../articles/service-bus-messaging/message-transfers-locks-settlement.md#peeklock

**Service Bus output binding**

When you want the function to write a single message, the Service Bus output binding can bind to the following types:

| Type | Description |
| --- | --- |
| `string` | The message as a string. Use when the message is simple text. |
| `byte[]` | The bytes of the message. |
| JSON serializable types | An object representing the message. Functions attempts to serialize a plain-old CLR object (POCO) type into JSON data. |

When you want the function to write multiple messages, the Service Bus output binding can bind to the following types:

| Type | Description |
| --- | --- |
| `T[]` where `T` is one of the single message types | An array containing multiple message. Each entry represents one message. | 

For other output scenarios, create and use a [ServiceBusClient] with other types from [Azure.Messaging.ServiceBus] directly. See [Register Azure clients](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#register-azure-clients) for an example of using dependency injection to create a client type from the Azure SDK.

[Azure.Messaging.ServiceBus]: /dotnet/api/azure.messaging.servicebus
[ServiceBusClient]: /dotnet/api/azure.messaging.servicebus.servicebusclient

**Extension 4.x**

Earlier versions of extensions in the isolated worker process only support binding to `string`, `byte[]`, and JSON serializable types. Additional options are available to **Extension 5.x+**.

---

[Azure.Messaging.ServiceBus]: /dotnet/api/azure.messaging.servicebus
[ServiceBusReceivedMessage]: /dotnet/api/azure.messaging.servicebus.servicebusreceivedmessage
[ServiceBusMessage]: /dotnet/api/azure.messaging.servicebus.servicebusmessage
[ServiceBusClient]: /dotnet/api/azure.messaging.servicebus.servicebusclient
[ServiceBusSender]: /dotnet/api/azure.messaging.servicebus.servicebussender

[ServiceBusMessageActions]: /dotnet/api/microsoft.azure.webjobs.servicebus.servicebusmessageactions
[ServiceBusSessionMessageActions]: /dotnet/api/microsoft.azure.webjobs.servicebus.servicebussessionmessageactions
[ServiceBusReceiveActions]: /dotnet/api/microsoft.azure.webjobs.servicebus.servicebusreceiveactions

[Microsoft.Azure.ServiceBus]: /dotnet/api/microsoft.azure.servicebus
[Message]: /dotnet/api/microsoft.azure.servicebus.message
[IMessageReceiver]: /dotnet/api/microsoft.azure.servicebus.core.imessagereceiver
[MessageReceiver]: /dotnet/api/microsoft.azure.servicebus.core.messagereceiver
[IMessageSession]: /dotnet/api/microsoft.azure.servicebus.imessagesession
[MessageSender]: /dotnet/api/microsoft.azure.servicebus.core.messagesender
