---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_dotnet_class_library/15_Triggers_and_bindings"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop legacy C# class library functions using Azure Functions - Triggers and bindings

[← Binding at runtime](<14_Binding_at_runtime.md>) · [overview ↑](<_index.md>) · section 15/15 of [Develop legacy C# class library functions using Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/15)** - Understand how to use C# to develop and publish code as class libraries that run in-process with the Azure Functions runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library](https://learn.microsoft.com/en-us/azure/azure-functions/functions-dotnet-class-library); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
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

## Next steps

> [!div class="nextstepaction"]
> [Learn more about triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>)

> [!div class="nextstepaction"]
> [Learn more about best practices for Azure Functions](<../../07_Security_Monitoring_and_Troubleshooting/functions_best_practices/_index.md>)
