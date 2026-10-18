---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_table_storage/01_Supported_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-table-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to and from Azure Table storage using Azure Data Factory or Synapse Analytics - Supported capabilities

[← overview](<_index.md>) · [Create an Azure Table storage linked service using UI →](<02_Create_an_Azure_Table_storage_link.md>) · section 1/6 of [Copy data to and from Azure Table storage using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to copy data from supported source stores to Azure Table storage, or from Table storage to supported sink stores, using Azure Data Factory or Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-table-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-table-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This Azure Table storage connector is supported for the following capabilities:

| Supported capabilities|IR | Managed private endpoint|
|---------| --------| --------|
|[Copy activity](<../copy_activity_overview/_index.md>) (source/sink)|&#9312; &#9313;|✓ Exclude storage account V1|
|[Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)|&#9312; &#9313;|✓ Exclude storage account V1|

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

You can copy data from any supported source data store to Table storage. You also can copy data from Table storage to any supported sink data store. For a list of data stores that are supported as sources or sinks by the copy activity, see the [Supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>) table.

Specifically, this Azure Table connector supports copying data by using account key and service shared access signature authentications.

## Get started

To perform the copy activity with a pipeline, you can use one of the following tools or SDKs:

- [Copy Data tool](<../../02_Quickstarts/quickstart_hello_world_copy_data_tool.md>)
- [Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal)
- [.NET SDK](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>)
- [Python SDK](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_python/_index.md>)
- [Azure PowerShell](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>)
- [REST API](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_rest_api/_index.md>)
- [Azure Resource Manager template](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/_index.md>)
