---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb/21_Output_configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB bindings for Azure Functions 1.x - Output - configuration

[← Output - attributes](<20_Output_attributes.md>) · [overview ↑](<_index.md>) · section 21/21 of [Azure Cosmos DB bindings for Azure Functions 1.x](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/21)** - Understand how to use Azure Cosmos DB triggers and bindings in Azure Functions 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains the binding configuration properties that you set in the *function.json* file and the `DocumentDB` attribute.

|function.json property | Attribute property |Description|
|---------|---------|----------------------|
|**type**     | n/a | Must be set to `documentdb`.        |
|**direction**     | n/a | Must be set to `out`.         |
|**name**     | n/a | Name of the binding parameter that represents the document in the function.  |
|**databaseName** | **DatabaseName**|The database containing the collection where the document is created.     |
|**collectionName** |**CollectionName**  | The name of the collection where the document is created. |
|**createIfNotExists**  |**CreateIfNotExists**    | A boolean value to indicate whether the collection is created when it doesn't exist. The default is *false* because new collections are created with reserved throughput, which has cost implications. For more information, see the [pricing page](https://azure.microsoft.com/pricing/details/documentdb/).  |
|**partitionKey**|**PartitionKey** |When `CreateIfNotExists` is true, defines the partition key path for the created collection.|
|**collectionThroughput**|**CollectionThroughput**| When `CreateIfNotExists` is true, defines the [throughput](https://learn.microsoft.com/en-us/azure/cosmos-db/set-throughput) of the created collection.|
|**connection**    |**ConnectionStringSetting** |The name of the app setting containing your Azure Cosmos DB connection string.        |

When you're developing locally, add your application settings in the [local.settings.json file](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local#local-settings-file) in the `Values` collection.

## Output - usage

By default, when you write to the output parameter in your function, a document is created in your database. This document has an automatically generated GUID as the document ID. You can specify the document ID of the output document by specifying the `id` property in the JSON object passed to the output parameter.

> [!Note]
> When you specify the ID of an existing document, it gets overwritten by the new output document.

## Exceptions and return codes

| Binding | Reference |
|---|---|
| Azure Cosmos DB | [HTTP status codes for Azure Cosmos DB](https://learn.microsoft.com/en-us/rest/api/cosmos-db/http-status-codes-for-cosmosdb) |

## Next steps

* [Learn more about serverless database computing with Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/serverless-computing-database)
* [Learn more about Azure Functions triggers and bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings)
