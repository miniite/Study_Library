---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_netezza/01_Supported_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-netezza"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Netezza by using Azure Data Factory or Synapse Analytics - Supported capabilities

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/9 of [Copy data from Netezza by using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - Learn how to copy data from Netezza to supported sink data stores using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-netezza](https://learn.microsoft.com/en-us/azure/data-factory/connector-netezza); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This Netezza connector is supported for the following capabilities:

| Supported capabilities|IR |
|---------| --------|
|[Copy activity](<../copy_activity_overview/_index.md>) (source/-)|&#9312; (only for version 1.0) &#9313;|
|[Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)|&#9312; (only for version 1.0) &#9313;|

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

For a list of data stores that Copy Activity supports as sources and sinks, see [Supported data stores and formats](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).

This Netezza connector supports:

- Parallel copying from source. See the [Parallel copy from Netezza](#parallel-copy-from-netezza) section for details.
- Netezza Performance Server version 11.
- Windows versions in this [article](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/03_Prerequisites.md#prerequisites>).

The service provides a built-in driver to enable connectivity. You don't need to manually install any driver to use this connector.

For version 2.0, you need to [install a IBM Netezza ODBC driver](#install-netezza-odbc-driver-for-the-version-20) manually. For version 1.0, the service provides a built-in driver to enable connectivity. You don't need to manually install any driver to use this connector.
