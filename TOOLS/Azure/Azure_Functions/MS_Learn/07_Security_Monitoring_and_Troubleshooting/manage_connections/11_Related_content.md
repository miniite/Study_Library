---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting/manage_connections/11_Related_content"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/07_Security_Monitoring_and_Troubleshooting"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure connections to remote services in Azure Functions - Related content

[← Azure App Configuration](<10_Azure_App_Configuration.md>) · [overview ↑](<_index.md>) · section 11/11 of [Configure connections to remote services in Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn how to securely and efficiently connect to remote services from your function app in Azure.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections](https://learn.microsoft.com/en-us/azure/azure-functions/manage-connections); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

+ [Use connectors in Azure Functions](<../../05_Triggers_and_Bindings/functions_connectors_overview/_index.md>) — Connect to services like Office 365, Teams, and SharePoint by using managed connectors with built-in OAuth and webhook handling.

+ For more information about why use static clients, see [Improper instantiation antipattern](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/improper-instantiation/).

+ For more Azure Functions performance tips, see [Optimize the performance and reliability of Azure Functions](<../functions_best_practices/_index.md>).

[Storage Blob Data Owner]: ../role-based-access-control/built-in-roles.md#storage-blob-data-owner
[Storage Blob Data Reader]: ../role-based-access-control/built-in-roles.md#storage-blob-data-reader
[Storage Queue Data Contributor]: ../role-based-access-control/built-in-roles.md#storage-queue-data-contributor
[poison blobs]: functions-bindings-storage-blob-trigger.md#poison-blobs
[Storage Account Contributor]: ../role-based-access-control/built-in-roles.md#storage-account-contributor
[Storage Queue Data Reader]: ../role-based-access-control/built-in-roles.md#storage-queue-data-reader
[Storage Queue Data Message Processor]: ../role-based-access-control/built-in-roles.md#storage-queue-data-message-processor
[Storage Queue Data Message Sender]: ../role-based-access-control/built-in-roles.md#storage-queue-data-message-sender
[cosmosv4]: ./functions-bindings-cosmosdb-v2.md
[Cosmos DB Built-in Data Reader]: /azure/cosmos-db/how-to-setup-rbac#built-in-role-definitions
[Cosmos DB Built-in Data Contributor]: /azure/cosmos-db/how-to-setup-rbac#built-in-role-definitions
[Storage Table Data Reader]: ../role-based-access-control/built-in-roles.md#storage-table-data-reader
[Storage Table Data Contributor]: ../role-based-access-control/built-in-roles.md#storage-table-data-contributor
[Azure Event Hubs Data Receiver]: ../role-based-access-control/built-in-roles.md#azure-event-hubs-data-receiver
[Azure Event Hubs Data Sender]: ../role-based-access-control/built-in-roles.md#azure-event-hubs-data-sender
[Azure Event Hubs Data Owner]: ../role-based-access-control/built-in-roles.md#azure-event-hubs-data-owner
[EventGrid Contributor]: ../role-based-access-control//built-in-roles.md#eventgrid-contributor
[EventGrid Data Sender]: ../role-based-access-control/built-in-roles.md#eventgrid-data-sender 
[Azure Service Bus Data Receiver]: ../role-based-access-control/built-in-roles.md#azure-service-bus-data-receiver
[Azure Service Bus Data Sender]: ../role-based-access-control/built-in-roles.md#azure-service-bus-data-sender
[Azure Service Bus Data Owner]: ../role-based-access-control/built-in-roles.md#azure-service-bus-data-owner
[SignalR Service Owner]: ../role-based-access-control/built-in-roles.md#signalr-service-owner
[Storage Blob Data Contributor]: ../role-based-access-control/built-in-roles.md#storage-blob-data-contributor
[Key Vault Secrets User]: ../role-based-access-control/built-in-roles/security.md#key-vault-secrets-user
