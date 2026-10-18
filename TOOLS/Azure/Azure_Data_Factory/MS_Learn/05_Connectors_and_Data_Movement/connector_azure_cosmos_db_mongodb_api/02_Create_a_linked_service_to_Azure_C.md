---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_cosmos_db_mongodb_api/02_Create_a_linked_service_to_Azure_C"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from Azure Cosmos DB for MongoDB using Azure Data Factory or Synapse Analytics - Create a linked service to Azure Cosmos DB for MongoDB using UI

[← Supported capabilities](<01_Supported_capabilities.md>) · [Linked service properties →](<03_Linked_service_properties.md>) · section 2/7 of [Copy data to or from Azure Cosmos DB for MongoDB using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to copy data from supported source data stores to or from Azure Cosmos DB for MongoDB to supported sink stores using Azure Data Factory or Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following steps to create a linked service to Azure Cosmos DB for MongoDB in the Azure portal UI.

1. Browse to the Manage tab in your Azure Data Factory or Synapse workspace and select Linked Services, then click New:

    # [Azure Data Factory](#tab/data-factory)

    ![Create a new linked service with Azure Data Factory UI.](<../../_media/new_linked_service_496567.png>)

    # [Azure Synapse](#tab/synapse-analytics)

    ![Create a new linked service with Azure Synapse UI.](<../../_media/new_linked_service_synapse_28faa6.png>)

2. Search for *Azure Cosmos DB for MongoDB* and select that connector.

    ![Select the Azure Cosmos DB for MongoDB connector.](<../../_media/azure_cosmos_db_mongodb_api_connector_68282e.png>)    

1. Configure the service details, test the connection, and create the new linked service.

    ![Configure a linked service to Azure Cosmos DB for MongoDB.](<../../_media/configure_azure_cosmos_db_mongodb_api_li_6af189.png>)

## Connector configuration details

The following sections provide details about properties you can use to define Data Factory entities that are specific to Azure Cosmos DB for MongoDB.
