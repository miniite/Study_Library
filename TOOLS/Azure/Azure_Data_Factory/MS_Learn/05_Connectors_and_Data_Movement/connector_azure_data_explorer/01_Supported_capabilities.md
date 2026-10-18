---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_data_explorer/01_Supported_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from Azure Data Explorer using Azure Data Factory or Synapse Analytics - Supported capabilities

[← overview](<_index.md>) · [Getting started →](<02_Getting_started.md>) · section 1/7 of [Copy data to or from Azure Data Explorer using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to copy or transform data in Azure Data Explorer by using Data Factory or Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-explorer); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This Azure Data Explorer connector is supported for the following capabilities:

| Supported capabilities|IR |
|---------| --------|
|[Copy activity](<../copy_activity_overview/_index.md>) (source/sink)|&#9312; &#9313;|
|[Mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>) (source/sink)|&#9312; |
|[Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)|&#9312; &#9313;|

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

You can copy data from any supported source data store to Azure Data Explorer. You can also copy data from Azure Data Explorer to any supported sink data store. For a list of data stores that the copy activity supports as sources or sinks, see the [Supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>) table.

>**Note**
>Copying data to or from Azure Data Explorer through an on-premises data store by using self-hosted integration runtime is supported in version 3.14 and later.

With the Azure Data Explorer connector, you can do the following:

* Copy data by using Microsoft Entra application token authentication with a **service principal**.
* As a source, retrieve data by using a KQL (Kusto) query.
* As a sink, append data to a destination table.
