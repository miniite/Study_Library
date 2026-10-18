---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_cosmos_db/04_Dataset_properties"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Cosmos DB for NoSQL by using Azure Data Factory - Dataset properties

[← Linked service properties](<03_Linked_service_properties.md>) · [Copy Activity properties →](<05_Copy_Activity_properties.md>) · section 4/7 of [Copy and transform data in Azure Cosmos DB for NoSQL by using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to copy data to and from Azure Cosmos DB for NoSQL, and transform data in Azure Cosmos DB for NoSQL using Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-cosmos-db); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a full list of sections and properties that you can use to define datasets, see [Datasets and linked services](<../../04_Core_Concepts/concepts_datasets_linked_services/_index.md>).

The following properties are supported for Azure Cosmos DB for NoSQL dataset: 

| Property | Description | Required |
|:--- |:--- |:--- |
| type | Set the **type** property of the dataset to **CosmosDbSqlApiCollection**. |Yes |
| collectionName |Enter the name of the Azure Cosmos DB document collection. |Yes |

If you use the **DocumentDbCollection** type dataset, Azure Data Factory still supports it as-is for backward compatibility for Copy and Lookup activity. It's not supported for Data Flow. Use the new model going forward.

**Example**

```json
{
    "name": "CosmosDbSQLAPIDataset",
    "properties": {
        "type": "CosmosDbSqlApiCollection",
        "linkedServiceName":{
            "referenceName": "<Azure Cosmos DB linked service name>",
            "type": "LinkedServiceReference"
        },
        "schema": [],
        "typeProperties": {
            "collectionName": "<collection name>"
        }
    }
}
```
