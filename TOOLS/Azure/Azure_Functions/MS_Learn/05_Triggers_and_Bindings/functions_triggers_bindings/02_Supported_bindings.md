---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_triggers_bindings/02_Supported_bindings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions triggers and bindings - Supported bindings

[← Trigger and binding definitions](<01_Trigger_and_binding_definitions.md>) · [SDK types →](<03_SDK_types.md>) · section 2/6 of [Azure Functions triggers and bindings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use triggers and bindings to connect your Azure function to online events and cloud-based services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This table shows the triggers and bindings available in Azure Functions:<sup>1</sup>

| Type | Trigger | Input | Output |
| ---- | :-----: | :---: | :----: |
| [Blob Storage](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-blob) | ✔ | ✔ | ✔ |
| [Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2) | ✔ | ✔ | ✔ |
| [Azure Data Explorer](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-data-explorer) | | ✔ | ✔ |
| [Azure SQL](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-azure-sql) | ✔ | ✔ | ✔ |
| [Event Grid](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-grid) | ✔ | | ✔ |
| [Event Hubs](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-hubs) | ✔ | | ✔ |
| [HTTP and webhooks](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-http-webhook) | ✔ | | ✔ |
| [IoT Hub](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-event-iot) | ✔ | | |
| [Kafka](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-kafka)<sup>2</sup> | ✔ | | ✔ |
| [Model Context Protocol](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-mcp) | ✔ | | |
| [Queue Storage](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-queue) | ✔ | | ✔ |
| [Redis](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cache) | ✔ | ✔ | ✔ |
| [RabbitMQ](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-rabbitmq)<sup>2</sup> | ✔ | | ✔ |
| [SendGrid](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-sendgrid) | | | ✔ |
| [Service Bus](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-service-bus) | ✔ | | ✔ |
| [Azure SignalR Service](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-signalr-service) | ✔ | ✔ | ✔ |
| [Table Storage](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-storage-table) | | ✔ | ✔ |
| [Timer](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-timer) | ✔ | | |
| [Twilio](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-twilio) | | | ✔ |
| [Managed connector](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-connectors-overview) | ✔ | | |

1. Register all bindings except HTTP and timer. See [Register Azure Functions binding extensions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-register).
1. Triggers aren't supported in the Consumption plan. This binding type requires [runtime-driven triggers](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-target-based-scaling#premium-plan-with-runtime-scale-monitoring-enabled).

For information about which bindings are in preview or are approved for production use, see [Supported languages](<../../04_Languages_and_Development/supported_languages/_index.md>).

Specific versions of binding extensions are supported only while the underlying service SDK is supported. Changes to support in the underlying service SDK version affect the support for the consuming extension.

### Managed connectors

Managed connectors in [Azure Connector Namespace](https://learn.microsoft.com/en-us/azure/azure-functions/../connector-namespace/connector-namespace-overview) extend the services available through supported bindings. You can use connector triggers and SDK actions to integrate with services such as Microsoft 365, Teams, and SharePoint while Connector Namespace manages webhooks, authentication, and retries. To learn more, see [Use managed connectors in Azure Functions](<../functions_connectors_overview/_index.md>).
