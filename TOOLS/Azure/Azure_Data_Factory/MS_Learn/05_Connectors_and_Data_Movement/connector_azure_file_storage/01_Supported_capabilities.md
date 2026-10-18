---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_file_storage/01_Supported_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from or to Azure Files by using Azure Data Factory - Supported capabilities

[← overview](<_index.md>) · [Create a linked service to Azure Files using UI →](<02_Create_a_linked_service_to_Azure_F.md>) · section 1/18 of [Copy data from or to Azure Files by using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/18)** - Learn how to copy data from Azure Files to supported sink data stores (or) from supported source data stores to Azure Files by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-file-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This Azure Files connector is supported for the following capabilities:

| Supported capabilities|IR | Managed private endpoint|
|---------| --------| --------|
|[Copy activity](<../copy_activity_overview/_index.md>) (source/sink)|&#9312; &#9313;|✓ Exclude storage account V1|
|[Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)|&#9312; &#9313;|✓ Exclude storage account V1|
|[GetMetadata activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>)|&#9312; &#9313;|✓ Exclude storage account V1|
|[Delete activity](<../delete_activity/_index.md>)|&#9312; &#9313;|✓ Exclude storage account V1|

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

You can copy data from Azure Files to any supported sink data store, or copy data from any supported source data store to Azure Files. For a list of data stores that Copy Activity supports as sources and sinks, see [Supported data stores and formats](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).

Specifically, this Azure Files connector supports:

- Copying files by using account key or service shared access signature (SAS) authentications.
- Copying files as-is or parsing/generating files with the [supported file formats and compression codecs](<../supported_file_formats_and_compression_codecs.md>).

## Getting started

To perform the copy activity with a pipeline, you can use one of the following tools or SDKs:

- [Copy Data tool](<../../02_Quickstarts/quickstart_hello_world_copy_data_tool.md>)
- [Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal)
- [.NET SDK](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>)
- [Python SDK](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_python/_index.md>)
- [Azure PowerShell](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>)
- [REST API](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_rest_api/_index.md>)
- [Azure Resource Manager template](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_resource_manag/_index.md>)
