---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_mongodb/03_Linked_service_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from or to MongoDB by using Azure Data Factory or Synapse Analytics - Linked service properties

[← Create a linked service to MongoDB by using the UI](<02_Create_a_linked_service_to_MongoDB.md>) · [Dataset properties →](<04_Dataset_properties.md>) · section 3/5 of [Copy data from or to MongoDB by using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to copy data from MongoDB to supported sink data stores, or from supported source data stores to MongoDB, using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb](https://learn.microsoft.com/en-us/azure/data-factory/connector-mongodb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the supported properties for a MongoDB linked service:

| Property | Description | Required |
|:--- |:--- |:--- |
| type |Set the type property to: **MongoDbV2** |Yes |
| connectionString |Specify the MongoDB connection string, such as `mongodb://[username:password@]host[:port][/[database][?options]]`. For more details, see [MongoDB manual on connection string](https://docs.mongodb.com/manual/reference/connection-string/).<br><br>You can also put a connection string in Azure Key Vault. For more details, see [Store credentials in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>). |Yes |
| database | Name of the database that you want to access. | Yes |
| connectVia | The [Integration Runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/_index.md>) to use to connect to the data store. To learn more, see the [Prerequisites](#prerequisites) section. If you don't specify this property, the default Azure Integration Runtime is used. |No |

**Example:**

```json
{
    "name": "MongoDBLinkedService",
    "properties": {
        "type": "MongoDbV2",
        "typeProperties": {
            "connectionString": "mongodb://[username:password@]host[:port][/[database][?options]]",
            "database": "myDatabase"
        },
        "connectVia": {
            "referenceName": "<name of Integration Runtime>",
            "type": "IntegrationRuntimeReference"
        }
    }
}
```
