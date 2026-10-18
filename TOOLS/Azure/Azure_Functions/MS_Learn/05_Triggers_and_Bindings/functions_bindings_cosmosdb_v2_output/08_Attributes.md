---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_output/08_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB output binding for Azure Functions 2.x and higher - Attributes

[← Example - HTTP trigger, save multiple documents to database via OutputBinding](<07_Example_HTTP_trigger_save_multiple.md>) · [Decorators →](<09_Decorators.md>) · section 8/13 of [Azure Cosmos DB output binding for Azure Functions 2.x and higher](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/13)** - Learn to use the Azure Cosmos DB output binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) and [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) C# libraries use attributes to define the function. C# script instead uses a function.json configuration file as described in the [C# scripting guide](<../../04_Languages_and_Development/functions_reference_csharp/_index.md>).

**Extension 4.x+**

|Attribute property | Description|
|---------|----------------------|
|**Connection** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being monitored. For more information, see [Connections](#connections).|
|**DatabaseName**  | The name of the Azure Cosmos DB database with the container being monitored. |
|**ContainerName** | The name of the container being monitored. |
|**CreateIfNotExists**  | A boolean value to indicate whether the container is created when it doesn't exist. The default is *false* because new containers are created with reserved throughput, which has cost implications. For more information, see the [pricing page](https://azure.microsoft.com/pricing/details/cosmos-db/).  |
|**PartitionKey**| When `CreateIfNotExists` is true, it defines the partition key path for the created container. May include binding parameters.|
|**ContainerThroughput** | When `CreateIfNotExists` is true, it defines the [throughput](https://learn.microsoft.com/en-us/azure/cosmos-db/set-throughput) of the created container. |
|**PreferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, `East US,South Central US,North Europe`. |

**Functions 2.x+**

|Attribute property | Description|
|---------|----------------------|
|**ConnectionStringSetting** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being monitored. For more information, see [Connections](#connections).|
|**DatabaseName**  | The name of the Azure Cosmos DB database with the collection being monitored. |
|**CollectionName** | The name of the collection being monitored. |
|**CreateIfNotExists**  | A boolean value to indicate whether the collection is created when it doesn't exist. The default is *false* because new collections are created with reserved throughput, which has cost implications. For more information, see the [pricing page](https://azure.microsoft.com/pricing/details/cosmos-db/).  |
|**PartitionKey**| When `CreateIfNotExists` is true, it defines the partition key path for the created collection. May include binding parameters.|
|**CollectionThroughput** | When `CreateIfNotExists` is true, it defines the [throughput](https://learn.microsoft.com/en-us/azure/cosmos-db/set-throughput) of the created collection. |
|**PreferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, `East US,South Central US,North Europe`. |
|**UseMultipleWriteLocations**| (Optional) When set to `true` along with `PreferredLocations`, supports [multi-region writes](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-manage-database-account#configure-multiple-write-regions) in the Azure Cosmos DB service. |

**Extension 4.x+**

|Attribute property | Description|
|---------|----------------------|
|**Connection** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being monitored. For more information, see [Connections](#connections).|
|**DatabaseName**  | The name of the Azure Cosmos DB database with the container being monitored. |
|**ContainerName** | The name of the container being monitored. |
|**CreateIfNotExists**  | A boolean value to indicate whether the container is created when it doesn't exist. The default is *false* because new containers are created with reserved throughput, which has cost implications. For more information, see the [pricing page](https://azure.microsoft.com/pricing/details/cosmos-db/).  |
|**PartitionKey**| When `CreateIfNotExists` is true, it defines the partition key path for the created container. May include binding parameters.|
|**ContainerThroughput** | When `CreateIfNotExists` is true, it defines the [throughput](https://learn.microsoft.com/en-us/azure/cosmos-db/set-throughput) of the created container. |
|**PreferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, `East US,South Central US,North Europe`. |

**Functions 2.x+**

|Attribute property | Description|
|---------|----------------------|
|**ConnectionStringSetting** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being monitored. For more information, see [Connections](#connections).|
|**DatabaseName**  | The name of the Azure Cosmos DB database with the collection being monitored. |
|**CollectionName** | The name of the collection being monitored. |
|**CreateIfNotExists**  | A boolean value to indicate whether the collection is created when it doesn't exist. The default is *false* because new collections are created with reserved throughput, which has cost implications. For more information, see the [pricing page](https://azure.microsoft.com/pricing/details/cosmos-db/).  |
|**PartitionKey**| When `CreateIfNotExists` is true, it defines the partition key path for the created collection. May include binding parameters.|
|**CollectionThroughput** | When `CreateIfNotExists` is true, it defines the [throughput](https://learn.microsoft.com/en-us/azure/cosmos-db/set-throughput) of the created collection. |
|**PreferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, `East US,South Central US,North Europe`. |
|**UseMultipleWriteLocations**| (Optional) When set to `true` along with `PreferredLocations`, supports [multi-region writes](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-manage-database-account#configure-multiple-write-regions) in the Azure Cosmos DB service. |

---
