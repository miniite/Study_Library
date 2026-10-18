---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/functions_bindings_error_pages/07_Binding_error_codes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions error handling and retries - Binding error codes

[← Retry policies - Retry examples](<06_Retry_policies_Retry_examples.md>) · [overview ↑](<_index.md>) · section 7/7 of [Azure Functions error handling and retries](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to handle errors and retry events in Azure Functions, with links to specific binding errors, including information on retry policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-error-pages); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you're integrating with Azure services, errors might originate from the APIs of the underlying services. Information that relates to binding-specific errors is available in the "Exceptions and return codes" sections of the following articles:

- [Azure Cosmos DB](https://learn.microsoft.com/en-us/rest/api/cosmos-db/http-status-codes-for-cosmosdb)
- [Blob Storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_output/06_Connections.md#exceptions-and-return-codes>)
- [Event Grid](https://learn.microsoft.com/en-us/azure/azure-functions/../event-grid/troubleshoot-errors)
- [Event Hubs](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_output/06_Connections.md#exceptions-and-return-codes>)
- [IoT Hub](<../../05_Triggers_and_Bindings/functions_bindings_event_hubs_output/06_Connections.md#exceptions-and-return-codes>)
- [Notification Hubs](<../../05_Triggers_and_Bindings/functions_bindings_notification_hubs/05_Configuration.md#exceptions-and-return-codes>)
- [Queue Storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_queue_output/06_Connections.md#exceptions-and-return-codes>)
- [Service Bus](<../../05_Triggers_and_Bindings/functions_bindings_service_bus_output/05_Connections.md#exceptions-and-return-codes>)
- [Table Storage](<../../05_Triggers_and_Bindings/functions_bindings_storage_table_output/07_Usage.md#exceptions-and-return-codes>)

## Related content

- [Azure Functions triggers and bindings](<../../05_Triggers_and_Bindings/functions_triggers_bindings/_index.md>)
- [Best practices for reliable Azure functions](<../functions_best_practices/_index.md>)
