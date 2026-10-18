---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_runtime_1x_legacy/04_Bindings_included_in_runtime_1_x"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions runtime 1.x legacy reference - Bindings included in runtime 1.x

[← Monitor runtime 1.x apps with Application Insights](<03_Monitor_runtime_1_x_apps_with_Appl.md>) · [Table Storage bindings in runtime 1.x →](<05_Table_Storage_bindings_in_runtime.md>) · section 4/10 of [Azure Functions runtime 1.x legacy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/10)** - Review historical behavior and reference resources for apps that use the retired Azure Functions runtime 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions runtime 1.x is retired. When you migrate to runtime 4.x, use current binding extensions or an extension bundle and review each binding for configuration and type changes.

The following bindings were included with runtime 1.x. The C# attribute column shows the short names used in code. The corresponding class names have an `Attribute` suffix, such as `BlobTriggerAttribute`. C# script functions instead define bindings in the *function.json* file.

| Type | Trigger | Input | Output | C# attributes |
| ---- | :-----: | :---: | :----: | --- |
| [Blob Storage](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob) | Yes | Yes | Yes | `[BlobTrigger]` (trigger)<br/>`[Blob]` (input/output) |
| [Azure Cosmos DB](<../../05_Triggers_and_Bindings/functions_bindings_cosmosdb/_index.md>) | Yes | Yes | Yes | `[CosmosDBTrigger]` (trigger)<br/>`[DocumentDB]` (input/output) |
| [Event Grid](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-grid) | Yes | No | No | `[EventGridTrigger]` |
| [Event Hubs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-hubs) | Yes | No | Yes | `[EventHubTrigger]` (trigger)<br/>`[EventHub]` (output) |
| [HTTP and webhooks](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook) | Yes | No | Yes | `[HttpTrigger]` |
| [IoT Hub](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-event-iot) | Yes | No | No | `[EventHubTrigger]` |
| [Mobile Apps](<../../05_Triggers_and_Bindings/functions_bindings_mobile_apps/_index.md>) | No | Yes | Yes | `[MobileTable]` |
| [Notification Hubs](<../../05_Triggers_and_Bindings/functions_bindings_notification_hubs/_index.md>) | No | No | Yes | `[NotificationHub]` |
| [Queue Storage](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue) | Yes | No | Yes | `[QueueTrigger]` (trigger)<br/>`[Queue]` (output) |
| [SendGrid](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-sendgrid) | No | No | Yes | `[SendGrid]` |
| [Service Bus](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-service-bus) | Yes | No | Yes | `[ServiceBusTrigger]` (trigger)<br/>`[ServiceBus]` (output) |
| [Table Storage](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table) | No | Yes | Yes | `[Table]` |
| [Timer](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer) | Yes | No | No | `[TimerTrigger]` |
| [Twilio](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-twilio) | No | No | Yes | `[TwilioSms]` |

Function apps that use runtime 1.x automatically reference the [Microsoft.Azure.WebJobs](https://www.nuget.org/packages/Microsoft.Azure.WebJobs) NuGet package (version 2.x).

The Blob Storage, Queue Storage, and Table Storage triggers and bindings use version 7.2.1 of the [WindowsAzure.Storage](https://www.nuget.org/packages/WindowsAzure.Storage/7.2.1) NuGet package. If you reference a different version of the Storage SDK and bind to a Storage SDK type in your function signature, the Functions runtime might report that it can't bind to that type. Make sure your project references WindowsAzure.Storage 7.2.1.

## Blob Storage bindings in runtime 1.x

Runtime 1.x exposed types from the deprecated [Microsoft.WindowsAzure.Storage](https://learn.microsoft.com/en-us/dotnet/api/microsoft.windowsazure.storage) namespace. Newer types from [Azure.Storage.Blobs](https://learn.microsoft.com/en-us/dotnet/api/azure.storage.blobs) require a later extension and runtime 4.x.

## Queue Storage bindings in runtime 1.x

Runtime 1.x exposed types from the deprecated [Microsoft.WindowsAzure.Storage](https://learn.microsoft.com/en-us/dotnet/api/microsoft.windowsazure.storage) namespace. Newer types from [Azure.Storage.Queues](https://learn.microsoft.com/en-us/dotnet/api/azure.storage.queues) require a later extension and runtime 4.x.

For Queue Storage binding settings, see the [queues section of the runtime 1.x host.json reference](<../../11_Reference/functions_host_json_v1/06_queues.md#queues>). In runtime 1.x, the `maxPollingInterval` setting is expressed in milliseconds. In later runtime versions, its data type is `TimeSpan`.
