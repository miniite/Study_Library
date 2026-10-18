---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/02_Retries"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions error handling and retries - Retries

[← Handling errors](<01_Handling_errors.md>) · [Retry policies →](<03_Retry_policies.md>) · section 2/7 of [Azure Functions error handling and retries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to handle errors and retry events in Azure Functions, with links to specific binding errors, including information on retry policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Two kinds of retries are available for your functions:

- Built-in retry behaviors of individual trigger extensions
- Retry policies that the Azure Functions runtime provides

The following table indicates which triggers support retries and where the retry behavior is configured. It also links to more information about errors that come from the underlying services.

| Trigger/binding | Retry source | Configuration |
| ---- | ---- | ----- |
| Azure Cosmos DB | [Retry policies](#retry-policies) | Function-level |
| Azure Blob Storage | [Binding extension](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/12_Blob_receipts.md#poison-blobs>) |  [host.json](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue/_index.md>) |
| Azure Event Grid | [Binding extension](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/delivery-and-retry) | Event subscription |
| Azure Event Hubs | [Retry policies](#retry-policies) | Function-level |
| Kafka | [Retry policies](#retry-policies) | Function-level |
| Azure Queue Storage | [Binding extension](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue_trigger/07_Connections.md#poison-messages>) | [host.json](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue/_index.md>) |
| RabbitMQ | [Binding extension](<../../05_Triggers_and_Bindings/functions_bindings_rabbitmq_trigger/05_Usage.md#dead-letter-queues>) | [Dead letter queue](https://www.rabbitmq.com/dlx.html) |
| Azure Service Bus | [Binding extension](<../../05_Triggers_and_Bindings/functions_bindings_service_bus_trigger/_index.md>) | [host.json](<../../05_Triggers_and_Bindings/functions_bindings_service_bus/05_host_json_settings.md#hostjson-settings>)<sup>*</sup> |
| Timer | [Retry policies](#retry-policies) | Function-level |

<sup>*</sup> Requires version 5.x of the Azure Service Bus extension. In older extension versions, the [Service Bus dead letter queue](https://learn.microsoft.com/en-us/azure/azure-functions/../service-bus-messaging/service-bus-dead-letter-queues#maximum-delivery-count) implements retry behaviors.
