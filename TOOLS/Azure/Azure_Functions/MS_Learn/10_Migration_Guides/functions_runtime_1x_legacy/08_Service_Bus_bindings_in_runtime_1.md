---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_runtime_1x_legacy/08_Service_Bus_bindings_in_runtime_1"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions runtime 1.x legacy reference - Service Bus bindings in runtime 1.x

[← Event Grid bindings in runtime 1.x](<07_Event_Grid_bindings_in_runtime_1_x.md>) · [HTTP and webhook bindings in runtime 1.x →](<09_HTTP_and_webhook_bindings_in_runti.md>) · section 8/10 of [Azure Functions runtime 1.x legacy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Review historical behavior and reference resources for apps that use the retired Azure Functions runtime 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Runtime 1.x exposed types from the `Microsoft.ServiceBus.Messaging` namespace in `WindowsAzure.ServiceBus`, which was retired for Service Bus messaging on September 30, 2026. Migrate to Service Bus extension 5.x or later and runtime 4.x to use [Azure.Messaging.ServiceBus](https://learn.microsoft.com/en-us/dotnet/api/azure.messaging.servicebus) types.

> **Important**
> The Azure Service Bus libraries `WindowsAzure.ServiceBus`, `Microsoft.Azure.ServiceBus`, and `com.microsoft.azure.servicebus` were retired on September 30, 2026. They no longer receive official support or updates from Microsoft. Applications can continue to use these libraries with AMQP, but migrate to a supported library to receive security updates and bug fixes.
>
> For Service Bus, migrate to `Azure.Messaging.ServiceBus` for .NET or `com.azure:azure-messaging-servicebus` for Java. See the migration guides for [WindowsAzure.ServiceBus](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/servicebus/Azure.Messaging.ServiceBus/MigrationGuide_WindowsAzureServiceBus.md), [Microsoft.Azure.ServiceBus](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/servicebus/Azure.Messaging.ServiceBus/MigrationGuide.md), and [com.microsoft.azure:azure-servicebus](https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/servicebus/azure-messaging-servicebus/migration-guide.md).
>
> The Service Bus Messaging Protocol (SBMP) was also retired on September 30, 2026. Use AMQP for Service Bus messaging. Support for `WindowsAzure.ServiceBus` with Azure WCF Relay continues until further notice. For details, see the [retirement announcement](https://techcommunity.microsoft.com/blog/messagingonazureblog/some-azure-service-bus-sdk-libraries-will-be-retired-on-30-september-2026%E2%80%94migrat/3917853).

### Trigger usage

The queue or topic message trigger supports the following parameter types:

- [BrokeredMessage](https://learn.microsoft.com/en-us/dotnet/api/microsoft.servicebus.messaging.brokeredmessage) gives you the deserialized message with the [BrokeredMessage.GetBody<T>()](https://learn.microsoft.com/en-us/dotnet/api/microsoft.servicebus.messaging.brokeredmessage.getbody#Microsoft_ServiceBus_Messaging_BrokeredMessage_GetBody__1) method.
- [MessageReceiver](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.servicebus.core.messagereceiver) receives and acknowledges messages from the message container. This type is required when `autoComplete` is set to `false`.

In C# class libraries, the attribute's constructor takes the name of the queue or the topic and subscription. You can also specify the connection's access rights. If you don't specify access rights, the default is `Manage`.

### Service Bus account selection

Use the [ServiceBusAccountAttribute](https://github.com/Azure/azure-functions-servicebus-extension/blob/master/src/Microsoft.Azure.WebJobs.Extensions.ServiceBus/ServiceBusAccountAttribute.cs) to specify the Service Bus account. The constructor takes the name of an app setting that contains a Service Bus connection string. Apply the attribute at the parameter, method, or class level. The following example shows class-level and method-level attributes:

```csharp
[ServiceBusAccount("ClassLevelServiceBusAppSetting")]
public static class AzureFunctions
{
	[ServiceBusAccount("MethodLevelServiceBusAppSetting")]
	[FunctionName("ServiceBusQueueTriggerCSharp")]
	public static void Run(
		[ServiceBusTrigger("myqueue", AccessRights.Manage)]
		string myQueueItem, ILogger log)
	{
		// ...
	}
}
```

The following order determines which Service Bus account to use:

1. The `ServiceBusTrigger` attribute's `Connection` property.
1. The `ServiceBusAccount` attribute applied to the same parameter as the `ServiceBusTrigger` attribute.
1. The `ServiceBusAccount` attribute applied to the function.
1. The `ServiceBusAccount` attribute applied to the class.
1. The `AzureWebJobsServiceBus` app setting.

### Message metadata

The following properties are members of the [BrokeredMessage](https://learn.microsoft.com/en-us/dotnet/api/microsoft.servicebus.messaging.brokeredmessage) and [MessageReceiver](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.servicebus.core.messagereceiver) classes.

| Property | Type | Description |
| - | - | - |
| `ContentType` | `string` | A content type identifier used by the sender and receiver for application-specific logic. |
| `CorrelationId` | `string` | The correlation ID. |
| `DeadLetterSource` | `string` | The dead-letter source. |
| `DeliveryCount` | `Int32` | The number of deliveries. |
| `EnqueuedTimeUtc` | `DateTime` | The enqueued time in Coordinated Universal Time (UTC). |
| `ExpiresAtUtc` | `DateTime` | The expiration time in UTC. |
| `Label` | `string` | The application-specific label. |
| `MessageId` | `string` | A user-defined value that Service Bus can use to identify duplicate messages, if enabled. |
| `MessageReceiver` | `MessageReceiver` | Service Bus message receiver. Can be used to abandon, complete, or dead-letter the message. |
| `MessageSession` | `MessageSession` | A message receiver specifically for session-enabled queues and topics. |
| `ReplyTo` | `string` | The reply-to queue address. |
| `SequenceNumber` | `long` | The unique number assigned to a message by Service Bus. |
| `To` | `string` | The send-to address. |
| `UserProperties` | `IDictionary<string, object>` | Properties set by the sender. |

### Output usage

Use the [BrokeredMessage](https://learn.microsoft.com/en-us/dotnet/api/microsoft.servicebus.messaging.brokeredmessage) type when sending messages with metadata. Define parameters as `return` type attributes. If the parameter value is null when the function exits, Functions doesn't create a message.

For *function.json* bindings, `accessRights` accepts `manage` or `listen` and defaults to `manage`. If the connection string doesn't have **Manage** permission, set `accessRights` to `listen` to prevent the runtime from attempting management operations.

The runtime creates the queue if it doesn't exist and you set `accessRights` to `manage`.

### Host settings

For Service Bus binding settings, see the [runtime 1.x host.json reference](<../../11_Reference/functions_host_json_v1/07_serviceBus.md#servicebus>).
