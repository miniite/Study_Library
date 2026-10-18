---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_input/32_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB input binding for Azure Functions 2.x and higher - Attributes

[← Example - Queue trigger, get multiple docs, using SqlQuery](<31_Example_Queue_trigger_get_multiple.md>) · [Decorators →](<33_Decorators.md>) · section 32/37 of [Azure Cosmos DB input binding for Azure Functions 2.x and higher](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 32/37)** - Learn to use the Azure Cosmos DB input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) and [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) C# libraries use attributes to define the function. C# script instead uses a function.json configuration file as described in the [C# scripting guide](<../../04_Languages_and_Development/functions_reference_csharp/_index.md>).

**Extension 4.x+**

|Attribute property | Description|
|---------|----------------------|
|**Connection** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being queried. For more information, see [Connections](#connections).|
|**DatabaseName**  | The name of the Azure Cosmos DB database with the container being monitored. |
|**ContainerName** | The name of the container being monitored. |
|**PartitionKey**| Specifies the partition key value for the lookup. May include binding parameters. It is required for lookups in [partitioned](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview#logical-partitions) containers.|
|**Id**    | The ID of the document to retrieve. This property supports [binding expressions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns). Don't set both the `Id` and `SqlQuery` properties. If you don't set either one, the entire container is retrieved. |
|**SqlQuery**  | An Azure Cosmos DB SQL query used for retrieving multiple documents. The property supports runtime bindings, as in this example: `SELECT * FROM c where c.departmentId = {departmentId}`. Don't set both the `Id` and `SqlQuery` properties. If you don't set either one, the entire container is retrieved.|
|**PreferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, `East US,South Central US,North Europe`. |

**Functions 2.x+**

|Attribute property | Description|
|---------|----------------------|
|**ConnectionStringSetting** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being monitored. For more information, see [Connections](#connections).|
|**DatabaseName**  | The name of the Azure Cosmos DB database with the collection being monitored. |
|**CollectionName** | The name of the collection being monitored. |
|**PartitionKey**| Specifies the partition key value for the lookup. May include binding parameters. It is required for lookups in [partitioned](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview#logical-partitions) collections.|
|**Id**    | The ID of the document to retrieve. This property supports [binding expressions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns). Don't set both the `Id` and `SqlQuery` properties. If you don't set either one, the entire collection is retrieved. |
|**SqlQuery**  | An Azure Cosmos DB SQL query used for retrieving multiple documents. The property supports runtime bindings, as in this example: `SELECT * FROM c where c.departmentId = {departmentId}`. Don't set both the `Id` and `SqlQuery` properties. If you don't set either one, the entire collection is retrieved.|
|**PreferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, "East US,South Central US,North Europe". |

**Extension 4.x+**

|Attribute property | Description|
|---------|----------------------|
|**Connection** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being queried. For more information, see [Connections](#connections).|
|**DatabaseName**  | The name of the Azure Cosmos DB database with the container being monitored. |
|**ContainerName** | The name of the container being monitored. |
|**PartitionKey**| Specifies the partition key value for the lookup. May include binding parameters. It is required for lookups in [partitioned](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview#logical-partitions) containers.|
|**Id**    | The ID of the document to retrieve. This property supports [binding expressions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns). Don't set both the `Id` and `SqlQuery` properties. If you don't set either one, the entire container is retrieved. |
|**SqlQuery**  | An Azure Cosmos DB SQL query used for retrieving multiple documents. The property supports runtime bindings, as in this example: `SELECT * FROM c where c.departmentId = {departmentId}`. Don't set both the `Id` and `SqlQuery` properties. If you don't set either one, the entire container is retrieved.|
|**PreferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, `East US,South Central US,North Europe`. |

**Functions 2.x+**

|Attribute property | Description|
|---------|----------------------|
|**ConnectionStringSetting** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being monitored. For more information, see [Connections](#connections).|
|**DatabaseName**  | The name of the Azure Cosmos DB database with the collection being monitored. |
|**CollectionName** | The name of the collection being monitored. |
|**PartitionKey**| Specifies the partition key value for the lookup. May include binding parameters. It is required for lookups in [partitioned](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview#logical-partitions) collections.|
|**Id**    | The ID of the document to retrieve. This property supports [binding expressions](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-bindings-expressions-patterns). Don't set both the `Id` and `SqlQuery` properties. If you don't set either one, the entire collection is retrieved. |
|**SqlQuery**  | An Azure Cosmos DB SQL query used for retrieving multiple documents. The property supports runtime bindings, as in this example: `SELECT * FROM c where c.departmentId = {departmentId}`. Don't set both the `Id` and `SqlQuery` properties. If you don't set either one, the entire collection is retrieved.|
|**PreferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, "East US,South Central US,North Europe". |

---
