---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_service_bus_trigger/06_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Service Bus trigger for Azure Functions - Usage

[← Configuration](<05_Configuration.md>) · [Connections →](<07_Connections.md>) · section 6/9 of [Azure Service Bus trigger for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Learn to run an Azure Function when as Azure Service Bus messages are created.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following parameter types are supported by all C# modalities and extension versions:

| Type | Description |
| --- | --- |
| **[System.String](https://learn.microsoft.com/en-us/dotnet/api/system.string)** | Use when the message is simple text. |
| **byte[]** | Use for binary data messages. |
| **Object** | When a message contains JSON, Functions tries to deserialize the JSON data into known plain-old CLR object type. |

Messaging-specific parameter types contain additional message metadata. The specific types supported by the Service Bus trigger depend on the extension package version and the C# modality used.

**Extension v5.x**

Use the [ServiceBusReceivedMessage](https://learn.microsoft.com/en-us/dotnet/api/azure.messaging.servicebus.servicebusreceivedmessage) type to receive message metadata from Service Bus Queues and Subscriptions. To learn more, see [Messages, payloads, and serialization](https://learn.microsoft.com/en-us/azure/azure-functions/../service-bus-messaging/service-bus-messages-payloads).

In [C# class libraries](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), the attribute's constructor takes the name of the queue or the topic and subscription. 

Use the `Connection` property of the `ServiceBusTrigger` attribute to specify the name of an app setting that contains the Service Bus connection string:

```csharp
[FunctionName("ServiceBusQueueTriggerCSharp")]
public static void Run(
  [ServiceBusTrigger("myqueue", Connection = "ServiceBusAppSetting")]
  string myQueueItem,
  ILogger log)
{
  // ...
}
```

**Earlier extension versions**

Use the [Message](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.servicebus.message) type to receive messages with metadata. To learn more, see [Messages, payloads, and serialization](https://learn.microsoft.com/en-us/azure/azure-functions/../service-bus-messaging/service-bus-messages-payloads).

> **Important**
> The Azure Service Bus libraries `WindowsAzure.ServiceBus`, `Microsoft.Azure.ServiceBus`, and `com.microsoft.azure.servicebus` were retired on September 30, 2026. They no longer receive official support or updates from Microsoft. Applications can continue to use these libraries with AMQP, but migrate to a supported library to receive security updates and bug fixes.
>
> For Service Bus, migrate to `Azure.Messaging.ServiceBus` for .NET or `com.azure:azure-messaging-servicebus` for Java. See the migration guides for [WindowsAzure.ServiceBus](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/servicebus/Azure.Messaging.ServiceBus/MigrationGuide_WindowsAzureServiceBus.md), [Microsoft.Azure.ServiceBus](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/servicebus/Azure.Messaging.ServiceBus/MigrationGuide.md), and [com.microsoft.azure:azure-servicebus](https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/servicebus/azure-messaging-servicebus/migration-guide.md).
>
> The Service Bus Messaging Protocol (SBMP) was also retired on September 30, 2026. Use AMQP for Service Bus messaging. Support for `WindowsAzure.ServiceBus` with Azure WCF Relay continues until further notice. For details, see the [retirement announcement](https://techcommunity.microsoft.com/blog/messagingonazureblog/some-azure-service-bus-sdk-libraries-will-be-retired-on-30-september-2026%E2%80%94migrat/3917853).

In [C# class libraries](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), the attribute's constructor takes the name of the queue or the topic and subscription. 

Use the `Connection` property of the `ServiceBusTrigger` attribute to specify the name of an app setting that contains the Service Bus connection string:

```csharp
[FunctionName("ServiceBusQueueTriggerCSharp")]
public static void Run(
  [ServiceBusTrigger("myqueue", Connection = "ServiceBusAppSetting")]
  string myQueueItem,
  ILogger log)
{
  // ...
}
```

**Extension 5.x and higher**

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

**Earlier extension versions**

Earlier versions of this extension in the isolated worker process only support binding to messaging-specific types. Additional options are available to **extension 5.x and higher**

---

When the `Connection` property isn't defined, Functions looks for an app setting named `AzureWebJobsServiceBus`, which is the default name for the Service Bus connection string. You can also set the `Connection` property to specify the name of an application setting that contains the Service Bus connection string to use.

The incoming Service Bus message is available via a `ServiceBusQueueMessage` or `ServiceBusTopicMessage` parameter.

**Model v4**

Access the queue or topic message as the first argument to your function. The Service Bus message is passed into the function as either a string or JSON object.

**Model v3**

Access the queue or topic message by using `context.bindings.<name from function.json>`. The Service Bus message is passed into the function as either a string or JSON object.

---

The Service Bus instance is available via the parameter configured in the *function.json* file's name property.
The queue message is available to the function via a parameter typed as `func.ServiceBusMessage`. The Service Bus message is passed into the function as either a string or JSON object.

Functions also support Python SDK type bindings for Azure Service Bus, which lets you work with data using these underlying SDK types:

+ [`ServiceBusReceivedMessage`](https://learn.microsoft.com/en-us/python/api/azure-servicebus/azure.servicebus.servicebusreceivedmessage)

> **Important**
> Support for Service Bus SDK types support in Python is in Preview and is only supported for the Python v2 programming model. For more information, see [SDK types in Python](<../../04_Languages_and_Development/functions_reference_python/_index.md>).

For a complete example, see [the examples section](#example).
