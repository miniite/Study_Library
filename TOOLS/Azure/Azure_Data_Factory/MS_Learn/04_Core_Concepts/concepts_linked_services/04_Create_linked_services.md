---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_linked_services/04_Create_linked_services"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-linked-services"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Linked services in Azure Data Factory and Azure Synapse Analytics - Create linked services

[← Linked service JSON](<03_Linked_service_JSON.md>) · [overview ↑](<_index.md>) · section 4/4 of [Linked services in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about linked services in Azure Data Factory and Azure Synapse Analytics. Linked services link compute and data stores to the service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-linked-services](https://learn.microsoft.com/en-us/azure/data-factory/concepts-linked-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create linked services in the Azure Data Factory UX through the [management hub](<../../13_Authoring_Deployment_and_Scenarios/author_management_hub.md>) and any activities, datasets, or data flows that reference them.

You can create linked services by using one of these tools or SDKs: [.NET API](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>), [PowerShell](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>), [REST API](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_rest_api/_index.md>), [Azure Resource Manager Template](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/_index.md>), and [Azure portal](<../../02_Quickstarts/quickstart_create_data_factory.md>).

When you create a linked service, you need appropriate authorization to the designated service. If you don't have sufficient access, you can't see the available resources and need to use the manual entry option.

## Data store linked services

You can find the list of supported data stores in the [connector overview](<../../05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>) article. Select a data store to learn the supported connection properties.

## Compute linked services

Reference [compute environments supported](<../../07_Mapping_Data_Flows_and_Transforms/compute_linked_services/_index.md>) for details about different compute environments you can connect to from your service and the different configurations.

## Related content

- [Learn how to use credentials from a user-assigned managed identity in a linked service](<../../12_Security/credentials.md>).

See the following tutorials for step-by-step instructions for creating pipelines and datasets by using one of these tools or SDKs.

- [Quickstart: create a Data Factory using .NET](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>)
- [Quickstart: create a Data Factory using PowerShell](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>)
- [Quickstart: create a Data Factory using REST API](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_rest_api/_index.md>)
- [Quickstart: create a Data Factory using Azure portal](<../../02_Quickstarts/quickstart_create_data_factory.md>)
