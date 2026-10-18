---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_snowflake_legacy/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Snowflake V1 using Azure Data Factory or Azure Synapse Analytics - Prerequisites

[← Supported capabilities](<01_Supported_capabilities.md>) · [Create a linked service to Snowflake using UI →](<03_Create_a_linked_service_to_Snowfla.md>) · section 2/8 of [Copy and transform data in Snowflake V1 using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to copy and transform data in Snowflake V1 using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake-legacy](https://learn.microsoft.com/en-us/azure/data-factory/connector-snowflake-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your data store is located inside an on-premises network, an Azure virtual network, or Amazon Virtual Private Cloud, you need to configure a [self-hosted integration runtime](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>) to connect to it. Make sure to add the IP addresses that the self-hosted integration runtime uses to the allowed list. 

If your data store is a managed cloud data service, you can use the Azure Integration Runtime. If the access is restricted to IPs that are approved in the firewall rules, you can add [Azure Integration Runtime IPs](<../../12_Security/azure_integration_runtime_ip_addresses.md>) to the allowed list.

The Snowflake account that is used for Source or Sink should have the necessary `USAGE` access on the database and read/write access on schema and the tables/views under it. In addition, it should also have `CREATE STAGE` on the schema to be able to create the External stage with SAS URI.

The following Account properties values must be set

| Property         | Description                                                  | Required | Default
| :--------------- | :----------------------------------------------------------- | :------- | :-------
| REQUIRE_STORAGE_INTEGRATION_FOR_STAGE_CREATION             | Specifies whether to require a storage integration object as cloud credentials when creating a named external stage (using CREATE STAGE) to access a private cloud storage location.             | FALSE      | FALSE
| REQUIRE_STORAGE_INTEGRATION_FOR_STAGE_OPERATION            | Specifies whether to require using a named external stage that references a storage integration object as cloud credentials when loading data from or unloading data to a private cloud storage location. | FALSE | FALSE

For more information about the network security mechanisms and options supported by Data Factory, see [Data access strategies](<../../12_Security/data_access_strategies.md>).

## Get started

To perform the copy activity with a pipeline, you can use one of the following tools or SDKs:

- [Copy Data tool](<../../02_Quickstarts/quickstart_hello_world_copy_data_tool.md>)
- [Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal)
- [.NET SDK](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>)
- [Python SDK](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_python/_index.md>)
- [Azure PowerShell](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>)
- [REST API](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_rest_api/_index.md>)
- [Azure Resource Manager template](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/_index.md>)
