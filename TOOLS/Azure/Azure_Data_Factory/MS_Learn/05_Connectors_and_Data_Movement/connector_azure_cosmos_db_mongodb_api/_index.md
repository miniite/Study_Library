---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_cosmos_db_mongodb_api"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from Azure Cosmos DB for MongoDB using Azure Data Factory or Synapse Analytics

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to copy data from supported source data stores to or from Azure Cosmos DB for MongoDB to supported sink stores using Azure Data Factory or Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article outlines how to use Copy Activity in Azure Data Factory and Synapse Analytics pipelines to copy data from and to Azure Cosmos DB for MongoDB. The article builds on [Copy Activity](<../copy_activity_overview/_index.md>), which presents a general overview of Copy Activity.

> **Note**
> This connector is also available in [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/data-factory-overview). For Fabric-specific configuration and features, see the [Fabric Azure Cosmos DB for MongoDB connector documentation](https://learn.microsoft.com/en-us/fabric/data-factory/connector-azure-cosmos-db-for-mongodb-overview).

>**Note**
>This connector only supports copy data to/from Azure Cosmos DB for MongoDB. For Azure Cosmos DB for NoSQL, refer to the [Azure Cosmos DB for NoSQL connector](<../connector_azure_cosmos_db/_index.md>). Other API types are not currently supported.

## Sections (read in order)

1. [Supported capabilities](<01_Supported_capabilities.md>)
2. [Create a linked service to Azure Cosmos DB for MongoDB using UI](<02_Create_a_linked_service_to_Azure_C.md>)
3. [Linked service properties](<03_Linked_service_properties.md>)
4. [Dataset properties](<04_Dataset_properties.md>)
5. [Copy Activity properties](<05_Copy_Activity_properties.md>)
6. [Schema mapping](<06_Schema_mapping.md>)
7. [Data type mapping for Azure Cosmos DB for MongoDB](<07_Data_type_mapping_for_Azure_Cosmos.md>)
