---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_databricks_delta_lake/07_Monitoring"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-databricks-delta-lake"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to and from Azure Databricks Delta Lake using Azure Data Factory or Azure Synapse Analytics - Monitoring

[← Copy activity properties](<06_Copy_activity_properties.md>) · [overview ↑](<_index.md>) · section 7/7 of [Copy data to and from Azure Databricks Delta Lake using Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to copy data to and from Azure Databricks Delta Lake by using a copy activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-databricks-delta-lake](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-databricks-delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The same [copy activity monitoring experience](<../copy_activity_monitoring/_index.md>) is provided as for other connectors. In addition, because loading data from/to delta lake is running on your Azure Databricks cluster, you can further [view detailed cluster logs](https://learn.microsoft.com/en-us/azure/databricks/clusters/clusters-manage#view-compute-logs) and [monitor performance](https://learn.microsoft.com/en-us/azure/databricks/clusters/clusters-manage#cluster-performance).

## Lookup activity properties

For more information about the properties, see [Lookup activity](<../../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>).

The Lookup activity can return up to **1000** rows; if the result set contains more records, the first 1000 rows will be returned.

## Related content

For a list of data stores supported as sources and sinks by Copy activity, see [supported data stores and formats](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
