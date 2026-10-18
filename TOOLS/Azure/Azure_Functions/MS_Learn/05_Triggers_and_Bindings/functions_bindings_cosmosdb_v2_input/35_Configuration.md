---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_input/35_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB input binding for Azure Functions 2.x and higher - Configuration

[← Annotations](<34_Annotations.md>) · [Usage →](<36_Usage.md>) · section 35/37 of [Azure Cosmos DB input binding for Azure Functions 2.x and higher](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 35/37)** - Learn to use the Azure Cosmos DB input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Python v1 programming model._

**Model v4**

The following table explains the properties that you can set on the `options` object passed to the `input.cosmosDB()` method. The `type`, `direction`, and `name` properties don't apply to the v4 model.

**Model v3**

The following table explains the binding configuration properties that you set in the *function.json* file, where properties differ by extension version:  

---

The following table explains the binding configuration properties that you set in the *function.json* file, where properties differ by extension version:

**Extension 4.x+**

|function.json property | Description|
|---------|----------------------|
|**type** | Must be set to `cosmosDB`. |
|**direction** | Must be set to `in`. |
|**name** | The variable name used in function code that represents the list of documents with changes. |
|**connection** | The name of an app setting or setting container that specifies how to connect to the Azure Cosmos DB account being monitored. For more information, see [Connections](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-cosmosdb-v2-input#connections).|
|**databaseName**  | The name of the Azure Cosmos DB database with the container being monitored. |
|**containerName** | The name of the container being monitored. |
|**partitionKey**| Specifies the partition key value for the lookup. May include binding parameters. It is required for lookups in [partitioned](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview#logical-partitions) containers.|
|**id**    | The ID of the document to retrieve. This property supports [binding expressions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns). Don't set both the `id` and `sqlQuery` properties. If you don't set either one, the entire container is retrieved. |
|**sqlQuery**  | An Azure Cosmos DB SQL query used for retrieving multiple documents. The property supports runtime bindings, as in this example: `SELECT * FROM c where c.departmentId = {departmentId}`. Don't set both the `id` and `sqlQuery` properties. If you don't set either one, the entire container is retrieved.|
|**preferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, `East US,South Central US,North Europe`. |

**Functions 2.x+**

|function.json property | Description|
|---------|----------------------|
|**type** | Must be set to `cosmosDBTrigger`. |
|**direction** | Must be set to `in`. |
|**name** | The variable name used in function code that represents the list of documents with changes. |
|**connectionStringSetting** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being monitored. For more information, see [Connections](#connections).|
|**databaseName**  | The name of the Azure Cosmos DB database with the collection being monitored. |
|**collectionName** | The name of the collection being monitored. |
|**partitionKey**| Specifies the partition key value for the lookup. May include binding parameters. It is required for lookups in [partitioned](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview#logical-partitions) collections.|
|**id**    | The ID of the document to retrieve. This property supports [binding expressions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns). Don't set both the `id` and `sqlQuery` properties. If you don't set either one, the entire collection is retrieved. |
|**sqlQuery**  | An Azure Cosmos DB SQL query used for retrieving multiple documents. The property supports runtime bindings, as in this example: `SELECT * FROM c where c.departmentId = {departmentId}`. Don't set both the `id` and `sqlQuery` properties. If you don't set either one, the entire collection is retrieved.|
|**preferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, `East US,South Central US,North Europe`. |

---

See the [Example section](#example) for complete examples.
