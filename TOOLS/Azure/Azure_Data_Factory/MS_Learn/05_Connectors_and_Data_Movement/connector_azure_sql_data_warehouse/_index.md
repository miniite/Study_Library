---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-data-warehouse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Synapse Analytics by using Azure Data Factory or Synapse pipelines

**Learn page, split into 14 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-data-warehouse)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data to and from Azure Synapse Analytics, and transform data in Azure Synapse Analytics by using Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-data-warehouse](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-data-warehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use Copy Activity in Azure Data Factory or Synapse pipelines to copy data from and to Azure Synapse Analytics, and use Data Flow to transform data in Azure Data Lake Storage Gen2. To learn about Azure Data Factory, read the [introductory article](<../../01_Overview_and_Migration/introduction/_index.md>).

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Azure Synapse Analytics connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-azure-synapse-analytics-overview).

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Get started](<02_Get_started.md>)
3. [Create an Azure Synapse Analytics linked service using UI](<03_Create_an_Azure_Synapse_Analytics.md>)
4. [Linked service properties](<04_Linked_service_properties.md>)
5. [Dataset properties](<05_Dataset_properties.md>)
6. [Copy Activity properties](<06_Copy_Activity_properties.md>)
7. [Parallel copy from Azure Synapse Analytics](<07_Parallel_copy_from_Azure_Synapse_A.md>)
8. [Use COPY statement to load data into Azure Synapse Analytics](<08_Use_COPY_statement_to_load_data_in.md>)
9. [Use PolyBase to load data into Azure Synapse Analytics](<09_Use_PolyBase_to_load_data_into_Azu.md>)
10. [Use PolyBase to load data into Azure Synapse Analytics - Direct copy by using PolyBase](<10_Use_PolyBase_to_load_data_into_Azu.md>)
11. [Use PolyBase to load data into Azure Synapse Analytics - Staged copy by using PolyBase](<11_Use_PolyBase_to_load_data_into_Azu.md>)
12. [Use PolyBase to load data into Azure Synapse Analytics - Best practices for using PolyBase](<12_Use_PolyBase_to_load_data_into_Azu.md>)
13. [Mapping data flow properties](<13_Mapping_data_flow_properties.md>)
14. [Data type mapping for Azure Synapse Analytics](<14_Data_type_mapping_for_Azure_Synaps.md>)
