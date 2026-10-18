---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_service_bus_trigger/09_Message_metadata"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Service Bus trigger for Azure Functions - Message metadata

[← PeekLock behavior](<08_PeekLock_behavior.md>) · [overview ↑](<_index.md>) · section 9/9 of [Azure Service Bus trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Learn to run an Azure Function when as Azure Service Bus messages are created.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Messaging-specific types let you easily retrieve [metadata as properties of the object](<../functions_bindings_expressions_patterns/03_Trigger_metadata.md#trigger-metadata>). These properties depend on the extension package version and the C# modality used.

**Extension v5.x**

These properties are members of the [ServiceBusReceivedMessage](https://learn.microsoft.com/en-us/dotnet/api/azure.messaging.servicebus.servicebusreceivedmessage) class.

|Property|Type|Description|
|--------|----|-----------|
|`ApplicationProperties`|`ApplicationProperties`|Properties set by the sender.|
|`ContentType`|`string`|A content type identifier utilized by the sender and receiver for application-specific logic.|
|`CorrelationId`|`string`|The correlation ID.|
|`DeliveryCount`|`Int32`|The number of deliveries.|
|`EnqueuedTime`|`DateTime`|The enqueued time in UTC.|
|`ScheduledEnqueueTimeUtc`|`DateTime`|The scheduled enqueued time in UTC.|
|`ExpiresAt`|`DateTime`|The expiration time in UTC.|
|`MessageId`|`string`|A user-defined value that Service Bus can use to identify duplicate messages, if enabled.|
|`ReplyTo`|`string`|The reply to queue address.|
|`Subject`|`string`|The application-specific label which can be used in place of the `Label` metadata property.|
|`To`|`string`|The send to address.|

**Earlier extension versions**

These properties are members of the [Message](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.servicebus.message) class.

> **Important**
> The Azure Service Bus libraries `WindowsAzure.ServiceBus`, `Microsoft.Azure.ServiceBus`, and `com.microsoft.azure.servicebus` were retired on September 30, 2026. They no longer receive official support or updates from Microsoft. Applications can continue to use these libraries with AMQP, but migrate to a supported library to receive security updates and bug fixes.
>
> For Service Bus, migrate to `Azure.Messaging.ServiceBus` for .NET or `com.azure:azure-messaging-servicebus` for Java. See the migration guides for [WindowsAzure.ServiceBus](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/servicebus/Azure.Messaging.ServiceBus/MigrationGuide_WindowsAzureServiceBus.md), [Microsoft.Azure.ServiceBus](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/servicebus/Azure.Messaging.ServiceBus/MigrationGuide.md), and [com.microsoft.azure:azure-servicebus](https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/servicebus/azure-messaging-servicebus/migration-guide.md).
>
> The Service Bus Messaging Protocol (SBMP) was also retired on September 30, 2026. Use AMQP for Service Bus messaging. Support for `WindowsAzure.ServiceBus` with Azure WCF Relay continues until further notice. For details, see the [retirement announcement](https://techcommunity.microsoft.com/blog/messagingonazureblog/some-azure-service-bus-sdk-libraries-will-be-retired-on-30-september-2026%E2%80%94migrat/3917853).

|Property|Type|Description|
|--------|----|-----------|
|`ContentType`|`string`|A content type identifier utilized by the sender and receiver for application-specific logic.|
|`CorrelationId`|`string`|The correlation ID.|
|`DeliveryCount`|`Int32`|The number of deliveries.|
|`ScheduledEnqueueTimeUtc`|`DateTime`|The scheduled enqueued time in UTC.|
|`ExpiresAtUtc`|`DateTime`|The expiration time in UTC.|
|`Label`|`string`|The application-specific label.|
|`MessageId`|`string`|A user-defined value that Service Bus can use to identify duplicate messages, if enabled.|
|`ReplyTo`|`string`|The reply to queue address.|
|`To`|`string`|The send to address.|
|`UserProperties`|`IDictionary<string, object>`|Properties set by the sender. |

**Extension 5.x and higher**

These properties are members of the [ServiceBusReceivedMessage](https://learn.microsoft.com/en-us/dotnet/api/azure.messaging.servicebus.servicebusreceivedmessage) class.

|Property|Type|Description|
|--------|----|-----------|
|`ApplicationProperties`|`ApplicationProperties`|Properties set by the sender.|
|`ContentType`|`string`|A content type identifier utilized by the sender and receiver for application-specific logic.|
|`CorrelationId`|`string`|The correlation ID.|
|`DeliveryCount`|`Int32`|The number of deliveries.|
|`EnqueuedTime`|`DateTime`|The enqueued time in UTC.|
|`ScheduledEnqueueTimeUtc`|`DateTime`|The scheduled enqueued time in UTC.|
|`ExpiresAt`|`DateTime`|The expiration time in UTC.|
|`MessageId`|`string`|A user-defined value that Service Bus can use to identify duplicate messages, if enabled.|
|`ReplyTo`|`string`|The reply to queue address.|
|`Subject`|`string`|The application-specific label which can be used in place of the `Label` metadata property.|
|`To`|`string`|The send to address.|

**Earlier extension versions**

Earlier versions of this extension in the isolated worker process only support binding to messaging-specific types. Additional options are available to **Extension 5.x and higher**

---

## Next steps

- [Send Azure Service Bus messages from Azure Functions (Output binding)](<../functions_bindings_service_bus_output/_index.md>)

[upgrade your application to Functions 4.x]: ./migrate-version-1-version-4.md
[host-json-autoComplete]: ./functions-bindings-service-bus.md#hostjson-settings
