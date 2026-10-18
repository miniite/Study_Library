---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_mysql"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-mysql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from MySQL using Azure Data Factory or Synapse Analytics

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-mysql)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about MySQL connector in Azure Data Factory and Synapse Analytics that lets you copy data from a MySQL database to a data store supported as a sink.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-mysql](https://learn.microsoft.com/en-us/azure/data-factory/connector-mysql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use the Copy Activity in Azure Data Factory and Synapse Analytics pipelines to copy data from a MySQL database. It builds on the [copy activity overview](<../copy_activity_overview/_index.md>) article that presents a general overview of copy activity.

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric MySQL connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-mysql-database-overview).

>**Note**
>To copy data from or to [Azure Database for MySQL](https://learn.microsoft.com/en-us/azure/mysql/overview) service, use the specialized [Azure Database for MySQL connector](<../connector_azure_database_for_mysql/_index.md>).

> **Important**
> The MySQL connector version 1.0 is at [removal stage](<../connector_release_stages_and_timelines.md>). You are recommended to [upgrade the MySQL connector](#upgrade-the-mysql-driver-version) from version 1.0 to 2.0.

## Sections (read in order)

1. [Supported capabilities + Prerequisites](<01_Supported_capabilities_Prerequisit.md>)
2. [Create a linked service to MySQL using UI](<02_Create_a_linked_service_to_MySQL_u.md>)
3. [Linked service properties](<03_Linked_service_properties.md>)
4. [Dataset properties](<04_Dataset_properties.md>)
5. [Copy activity properties](<05_Copy_activity_properties.md>)
6. [Data type mapping for MySQL](<06_Data_type_mapping_for_MySQL.md>)
7. [Upgrade the MySQL connector](<07_Upgrade_the_MySQL_connector.md>)
