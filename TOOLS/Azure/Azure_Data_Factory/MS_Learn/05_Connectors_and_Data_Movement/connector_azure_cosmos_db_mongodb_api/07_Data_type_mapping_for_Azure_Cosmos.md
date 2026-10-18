---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_cosmos_db_mongodb_api/07_Data_type_mapping_for_Azure_Cosmos"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data to or from Azure Cosmos DB for MongoDB using Azure Data Factory or Synapse Analytics - Data type mapping for Azure Cosmos DB for MongoDB

[← Schema mapping](<06_Schema_mapping.md>) · [overview ↑](<_index.md>) · section 7/7 of [Copy data to or from Azure Cosmos DB for MongoDB using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to copy data from supported source data stores to or from Azure Cosmos DB for MongoDB to supported sink stores using Azure Data Factory or Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db-mongodb-api); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When copying data from Azure Cosmos DB for MongoDB, the following mappings are used from Azure Cosmos DB for MongoDB data types to interim data types used by the service internally. See [Schema and data type mappings](<../copy_activity_schema_and_type_mapping/_index.md>) to learn about how copy activity maps the source schema and data type to the sink.

| Azure Cosmos DB for MongoDB data type | Interim service data type |
| ------ | ------ |
| Date | Int64 |
| ObjectId | String |
| Decimal128 | String |
| TimeStamp | The most significant 32 bits -> Int64<br>The least significant 32 bits -> Int64 |
| String | String |
| Double | Double |
| Int32 | Int64 |
| Int64 | Int64 |
| Boolean | Boolean |
| Null | Null |
| JavaScript | String |
| Regular Expression | String |
| Min key | Int64 |
| Max key | Int64 |
| Binary | String |

## Related content

For a list of data stores that Copy Activity supports as sources and sinks, see [supported data stores](<../copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).
