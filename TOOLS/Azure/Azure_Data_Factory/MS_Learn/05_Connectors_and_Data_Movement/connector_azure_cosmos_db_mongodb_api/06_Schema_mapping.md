---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_cosmos_db_mongodb_api/06_Schema_mapping"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from Azure Cosmos DB for MongoDB using Azure Data Factory or Synapse Analytics - Schema mapping

[← Copy Activity properties](<05_Copy_Activity_properties.md>) · [Data type mapping for Azure Cosmos DB for MongoDB →](<07_Data_type_mapping_for_Azure_Cosmos.md>) · section 6/7 of [Copy data to or from Azure Cosmos DB for MongoDB using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to copy data from supported source data stores to or from Azure Cosmos DB for MongoDB to supported sink stores using Azure Data Factory or Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To copy data from Azure Cosmos DB for MongoDB to tabular sink or reversed, refer to [schema mapping](<../copy_activity_schema_and_type_mapping/01_Schema_mapping.md#schema-mapping>).

Specifically for writing into Azure Cosmos DB, to make sure you populate Azure Cosmos DB with the right object ID from your source data, for example, you have an "id" column in SQL database table and want to use the value of that as the document ID in MongoDB for insert/upsert, you need to set the proper schema mapping according to MongoDB strict mode definition (`_id.$oid`) as the following:

![Map ID in MongoDB sink](<../../_media/map_id_in_mongodb_sink_ad7fed.png>)

After copy activity execution, below BSON ObjectId is generated in sink:

```json
{
    "_id": ObjectId("592e07800000000000000000")
}
```
