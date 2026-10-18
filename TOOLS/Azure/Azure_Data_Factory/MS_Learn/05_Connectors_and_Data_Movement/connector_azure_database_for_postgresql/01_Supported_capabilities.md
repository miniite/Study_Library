---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_database_for_postgresql/01_Supported_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Database for PostgreSQL using Azure Data Factory or Synapse Analytics - Supported capabilities

[← overview](<_index.md>) · [Create a linked service to Azure Database for PostgreSQL using UI →](<02_Create_a_linked_service_to_Azure_D.md>) · section 1/13 of [Copy and transform data in Azure Database for PostgreSQL using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/13)** - Learn how to copy and transform data in Azure Database for PostgreSQL using Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This Azure Database for PostgreSQL connector is supported for the following capabilities:

| Supported capabilities | IR | Managed private endpoint | Connector supported versions |
|---------| --------| --------|
|[Copy activity](<../copy_activity_overview/_index.md>) (source/sink)|&#9312; &#9313;| |1.0 & 2.0 |
|[Mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>) (source/sink)|&#9312; | |1.0 & 2.0 |
|[Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)|&#9312; &#9313;| |1.0 & 2.0 |
|[Script activity](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_using_script/_index.md>)|&#9312; &#9313;| |2.0 |

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

The three activities work on Azure Database for PostgreSQL [Single Server](https://learn.microsoft.com/en-us/azure/postgresql/single-server/), [Flexible Server](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/), and [Azure Cosmos DB for PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/hyperscale/).

> **Important**
> Azure Database for PostgreSQL Single Server will be retired on March 28, 2025. Migrate to Flexible Server by that date. You can refer to this [article](https://learn.microsoft.com/en-us/azure/postgresql/migrate/migration-service/overview-migration-service-postgresql) and [FAQ](https://learn.microsoft.com/en-us/azure/postgresql/migrate/whats-happening-to-postgresql-single-server) for the migration guidance.

## Getting started

To perform the copy activity with a pipeline, you can use one of the following tools or SDKs:

- [Copy Data tool](<../../02_Quickstarts/quickstart_hello_world_copy_data_tool.md>)
- [Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal)
- [.NET SDK](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>)
- [Python SDK](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_python/_index.md>)
- [Azure PowerShell](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>)
- [REST API](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_rest_api/_index.md>)
- [Azure Resource Manager template](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/_index.md>)
