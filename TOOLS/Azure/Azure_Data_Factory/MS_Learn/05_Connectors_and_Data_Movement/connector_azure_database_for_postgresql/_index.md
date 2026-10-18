---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_database_for_postgresql"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Database for PostgreSQL using Azure Data Factory or Synapse Analytics

**Learn page, split into 13 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy and transform data in Azure Database for PostgreSQL using Azure Data Factory and Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-database-for-postgresql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use Copy Activity in Azure Data Factory and Synapse Analytics pipelines to copy data from and to Azure Database for PostgreSQL. And, how to use Data Flow to transform data in Azure Database for PostgreSQL. To learn more, read the introductory articles for [Azure Data Factory](<../../01_Overview_and_Migration/introduction/_index.md>) and [Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/overview-what-is).

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Azure Database for PostgreSQL connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-azure-database-for-postgresql-overview).

> **Important**
> The Azure Database for PostgreSQL version 2.0 provides improved native Azure Database for PostgreSQL support. If you're using the Azure Database for PostgreSQL version 1.0 in your solution, you're recommended to [upgrade your Azure Database for PostgreSQL connector](#upgrade-the-azure-database-for-postgresql-connector) at your earliest convenience.

This connector is specialized for the [Azure Database for PostgreSQL service](https://learn.microsoft.com/en-us/azure/postgresql/overview). To copy data from a generic PostgreSQL database located on-premises or in the cloud, use the [PostgreSQL connector](<../connector_postgresql/_index.md>).

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Create a linked service to Azure Database for PostgreSQL using UI](<02_Create_a_linked_service_to_Azure_D.md>)
3. [Linked service properties](<03_Linked_service_properties.md>)
4. [Linked service properties - Version 2.0](<04_Linked_service_properties_Version.md>)
5. [Linked service properties - Basic authentication](<05_Linked_service_properties_Basic_au.md>)
6. [Linked service properties - System-assigned managed identity authentication](<06_Linked_service_properties_System_a.md>)
7. [Linked service properties - User-assigned managed identity authentication](<07_Linked_service_properties_User_ass.md>)
8. [Linked service properties - Service principal authentication](<08_Linked_service_properties_Service.md>)
9. [Linked service properties - Version 1.0](<09_Linked_service_properties_Version.md>)
10. [Dataset properties](<10_Dataset_properties.md>)
11. [Copy activity properties](<11_Copy_activity_properties.md>)
12. [Parallel copy from Azure Database for PostgreSQL](<12_Parallel_copy_from_Azure_Database.md>)
13. [Mapping data flow properties](<13_Mapping_data_flow_properties.md>)
