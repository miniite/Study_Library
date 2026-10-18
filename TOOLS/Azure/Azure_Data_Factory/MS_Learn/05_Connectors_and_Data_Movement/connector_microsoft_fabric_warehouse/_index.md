---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_microsoft_fabric_warehouse"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-warehouse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Microsoft Fabric Warehouse using Azure Data Factory or Azure Synapse Analytics

**Learn page, split into 9 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-warehouse)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy and transform data to and from Microsoft Fabric Warehouse using Azure Data Factory or Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-warehouse](https://learn.microsoft.com/en-us/azure/data-factory/connector-microsoft-fabric-warehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use Copy Activity to copy data from and to Microsoft Fabric Warehouse. To learn more, read the introductory article for [Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>) or [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is).

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Data Warehouse connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-data-warehouse-overview).

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Linked service properties](<02_Linked_service_properties.md>)
3. [Create a Microsoft Fabric Warehouse linked service using UI](<03_Create_a_Microsoft_Fabric_Warehous.md>)
4. [Dataset properties](<04_Dataset_properties.md>)
5. [Copy activity properties](<05_Copy_activity_properties.md>)
6. [Parallel copy from Microsoft Fabric Warehouse](<06_Parallel_copy_from_Microsoft_Fabri.md>)
7. [Use COPY statement to load data into Microsoft Fabric Warehouse](<07_Use_COPY_statement_to_load_data_in.md>)
8. [Mapping data flow properties](<08_Mapping_data_flow_properties.md>)
9. [Data type mapping for Microsoft Fabric Warehouse](<09_Data_type_mapping_for_Microsoft_Fa.md>)
