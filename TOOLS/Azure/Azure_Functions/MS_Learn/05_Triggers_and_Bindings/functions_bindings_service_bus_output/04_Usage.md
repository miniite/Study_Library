---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_service_bus_output/04_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Service Bus output binding for Azure Functions - Usage

[← Configuration](<03_Configuration.md>) · [Connections →](<05_Connections.md>) · section 4/5 of [Azure Service Bus output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn to send Azure Service Bus messages from Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All C# modalities and extension versions support the following output parameter types:

| Type | Description |
| --- | --- |
| **[System.String](https://learn.microsoft.com/en-us/dotnet/api/system.string)** | Use when the message to write is simple text. When the parameter value is null when the function exits, Functions doesn't create a message.|
| **byte[]** | Use for writing binary data messages. When the parameter value is null when the function exits, Functions doesn't create a message. |
| **Object** | When a message contains JSON, Functions serializes the object into a JSON message payload. When the parameter value is null when the function exits, Functions creates a message with a null object.|

Messaging-specific parameter types contain extra message metadata and aren't compatible with JSON serialization. As a result, it isn't possible to use `ServiceBusMessage` with the output binding in the isolated model. The specific types supported by the output binding depend on the extension package version and the C# modality used.

**Extension v5.x**

Use the [ServiceBusMessage](https://learn.microsoft.com/en-us/dotnet/api/azure.messaging.servicebus.servicebusmessage) type when sending messages with metadata. Parameters are defined as `return` type attributes. Use an `ICollector<T>` or `IAsyncCollector<T>` to write multiple messages. A message is created when you call the `Add` method.

When the parameter value is null when the function exits, Functions doesn't create a message.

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

Use the [Message](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.servicebus.message) type when sending messages with metadata. Parameters are defined as `return` type attributes. Use an `ICollector<T>` or `IAsyncCollector<T>` to write multiple messages. A message is created when you call the `Add` method.

> **Important**
> The Azure Service Bus libraries `WindowsAzure.ServiceBus`, `Microsoft.Azure.ServiceBus`, and `com.microsoft.azure.servicebus` were retired on September 30, 2026. They no longer receive official support or updates from Microsoft. Applications can continue to use these libraries with AMQP, but migrate to a supported library to receive security updates and bug fixes.
>
> For Service Bus, migrate to `Azure.Messaging.ServiceBus` for .NET or `com.azure:azure-messaging-servicebus` for Java. See the migration guides for [WindowsAzure.ServiceBus](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/servicebus/Azure.Messaging.ServiceBus/MigrationGuide_WindowsAzureServiceBus.md), [Microsoft.Azure.ServiceBus](https://github.com/Azure/azure-sdk-for-net/blob/main/sdk/servicebus/Azure.Messaging.ServiceBus/MigrationGuide.md), and [com.microsoft.azure:azure-servicebus](https://github.com/Azure/azure-sdk-for-java/blob/main/sdk/servicebus/azure-messaging-servicebus/migration-guide.md).
>
> The Service Bus Messaging Protocol (SBMP) was also retired on September 30, 2026. Use AMQP for Service Bus messaging. Support for `WindowsAzure.ServiceBus` with Azure WCF Relay continues until further notice. For details, see the [retirement announcement](https://techcommunity.microsoft.com/blog/messagingonazureblog/some-azure-service-bus-sdk-libraries-will-be-retired-on-30-september-2026%E2%80%94migrat/3917853).

When the parameter value is null when the function exits, Functions doesn't create a message.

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

**Earlier extension versions**

Earlier versions of this extension in the isolated worker process only support binding to messaging-specific types. More options are available to **Extension 5.x and higher**

---

The queue or topic must already exist; if you specify a queue or topic that doesn't exist, the function fails.

Use the [Azure Service Bus SDK](https://learn.microsoft.com/en-us/azure/azure-functions/../service-bus-messaging/index.yml) rather than the built-in output binding.

**Model v4**

Access the output message by returning the value directly or using `context.extraOutputs.set()`.

**Model v3**

Access the output message by using `context.bindings.<name>` where `<name>` is the value specified in the `name` property of *function.json*.

---

Output to the Service Bus is available via the `Push-OutputBinding` cmdlet where you pass arguments that match the name designated by binding's name parameter in the *function.json* file.
The output function parameter must be defined as `func.Out[str]` or `func.Out[bytes]`. Refer to the [output example](#example) for details. 
Alternatively, you can use the [Azure Service Bus SDK](https://learn.microsoft.com/en-us/azure/azure-functions/../service-bus-messaging/index.yml) rather than the built-in output binding.
For a complete example, see [the examples section](#example).
