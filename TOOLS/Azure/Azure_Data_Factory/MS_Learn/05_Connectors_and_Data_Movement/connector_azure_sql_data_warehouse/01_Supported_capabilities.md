---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/01_Supported_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-data-warehouse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Synapse Analytics by using Azure Data Factory or Synapse pipelines - Supported capabilities

[← overview](<_index.md>) · [Get started →](<02_Get_started.md>) · section 1/14 of [Copy and transform data in Azure Synapse Analytics by using Azure Data Factory or Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/14)** - Learn how to copy data to and from Azure Synapse Analytics, and transform data in Azure Synapse Analytics by using Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-data-warehouse](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-data-warehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This Azure Synapse Analytics connector is supported for the following capabilities:

| Supported capabilities|IR | Managed private endpoint|
|---------| --------| --------|
|[Copy activity](<../copy_activity_overview/_index.md>) (source/sink)|&#9312; &#9313;|✓ |
|[Mapping data flow](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>) (source/sink)|&#9312; |✓ |
|[Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>)|&#9312; &#9313;|✓ |
|[GetMetadata activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/_index.md>)|&#9312; &#9313;|✓ |
|[Script activity](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_using_script/_index.md>)|&#9312; &#9313;|✓ |
|[Stored procedure activity](<../../07_Mapping_Data_Flows_and_Transforms/transform_data_using_stored_procedure.md>)|&#9312; &#9313;|✓ |

*&#9312; Azure integration runtime &#9313; Self-hosted integration runtime*

For Copy activity, this Azure Synapse Analytics connector supports these functions:

- Copy data by using SQL authentication and Microsoft Entra Application token authentication with a service principal or managed identities for Azure resources.
- As a source, retrieve data by using a SQL query or stored procedure. You can also choose to parallel copy from an Azure Synapse Analytics source. For more information, see [Parallel copy from Azure Synapse Analytics](#parallel-copy-from-azure-synapse-analytics).
- As a sink, load data by using [COPY statement](#use-copy-statement) or [PolyBase](#use-polybase-to-load-data-into-azure-synapse-analytics) or bulk insert. We recommend COPY statement or PolyBase for better copy performance. The connector also supports automatically creating destination table with DISTRIBUTION = ROUND_ROBIN if not exists based on the source schema.

> **Important**
> If you copy data by using an Azure Integration Runtime, configure a [server-level firewall rule](https://learn.microsoft.com/en-us/azure/azure-sql/database/firewall-configure) so that Azure services can access the [logical SQL server](https://learn.microsoft.com/en-us/azure/azure-sql/database/logical-servers).
> If you copy data by using a self-hosted integration runtime, configure the firewall to allow the appropriate IP range. This range includes the machine's IP that is used to connect to Azure Synapse Analytics.
