---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_trigger/04_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-trigger"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB trigger for Azure Functions 2.x and higher - Annotations

[← Decorators](<03_Decorators.md>) · [Configuration →](<05_Configuration.md>) · section 4/7 of [Azure Cosmos DB trigger for Azure Functions 2.x and higher](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn to use the Azure Cosmos DB trigger in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-trigger](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-trigger); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Extension 4.x+**

Because of schema changes in the Azure Cosmos DB SDK, version 4.x of the Azure Cosmos DB extension requires [azure-functions-java-library V3.0.0](https://central.sonatype.com/artifact/com.microsoft.azure.functions/azure-functions-java-library/3.0.0) for Java functions.

Use the `@CosmosDBTrigger` annotation on parameters that read data from Azure Cosmos DB. The annotation supports the following properties:

|Attribute property | Description|
|---------|----------------------|
|**connection** | The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account being monitored. For more information, see [Connections](#connections).|
|**name** | The name of the function. |
|**databaseName**  | The name of the Azure Cosmos DB database with the container being monitored. |
|**containerName** | The name of the container being monitored. |
|**leaseConnectionStringSetting** | (Optional) The name of an app setting or setting collection that specifies how to connect to the Azure Cosmos DB account that holds the lease container. <br><br> When not set, the `connection` value is used. This parameter is automatically set when the binding is created in the portal. The connection string for the leases container must have write permissions.|
|**leaseDatabaseName** | (Optional) The name of the database that holds the container used to store leases. When not set, the value of the `databaseName` setting is used. |
|**leaseContainerName** | (Optional) The name of the container used to store leases. When not set, the value `leases` is used. |
|**createLeaseContainerIfNotExists** | (Optional) When set to `true`, the leases container is automatically created when it doesn't already exist. The default value is `false`. When using Microsoft Entra identities if you set the value to `true`, creating containers isn't [an allowed operation](https://learn.microsoft.com/en-us/azure/cosmos-db/troubleshoot-forbidden#nondata-operations-arent-allowed) and your function app isn't allowed to start.|
|**leasesContainerThroughput** | (Optional) Defines the number of Request Units to assign when the leases container is created. This setting is only used when `CreateLeaseContainerIfNotExists` is set to `true`. This parameter is automatically set when the binding is created using the portal. |
|**leaseContainerPrefix** | (Optional) When set, the value is added as a prefix to the leases created in the Lease container for this function. Using a prefix allows two separate Azure Functions to share the same Lease container by using different prefixes. |
|**feedPollDelay**| (Optional) The time (in milliseconds) for the delay between polling a partition for new changes on the feed, after all current changes are drained. Default is 5,000 milliseconds, or 5 seconds.|
|**leaseAcquireInterval**| (Optional) When set, it defines, in milliseconds, the interval to kick off a task to compute if partitions are distributed evenly among known host instances. Default is 13000 (13 seconds). |
|**leaseExpirationInterval**| (Optional) When set, it defines, in milliseconds, the interval for which the lease is taken on a lease representing a partition. If the lease isn't renewed within this interval, it expires and ownership of the partition moves to another instance. Default is 60000 (60 seconds).|
|**leaseRenewInterval**| (Optional) When set, it defines, in milliseconds, the renewal interval for all leases for partitions currently held by an instance. Default is 17000 (17 seconds). |
|**maxItemsPerInvocation**| (Optional) When set, this property sets the maximum number of items received per Function call. If operations in the monitored container are performed through stored procedures, [transaction scope](https://learn.microsoft.com/en-us/azure/cosmos-db/stored-procedures-triggers-udfs#transactions) is preserved when reading items from the change feed. As a result, the number of items received could be higher than the specified value so that the items changed by the same transaction are returned as part of one atomic batch. |
|**startFromBeginning**| (Optional) This option tells the Trigger to read changes from the beginning of the container's change history instead of starting at the current time. Reading from the beginning only works the first time the trigger starts, as in subsequent runs, the checkpoints are already stored. Setting this option to `true` when there are leases already created has no effect. |
|**preferredLocations**| (Optional) Defines preferred locations (regions) for geo-replicated database accounts in the Azure Cosmos DB service. Values should be comma-separated. For example, `East US,South Central US,North Europe`. |

**Functions 2.x+**

From the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), use the `@CosmosDBTrigger` annotation on parameters that read data from Azure Cosmos DB. The annotation supports the following properties:

+ [name](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.name)
+ [connectionStringSetting](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.connectionstringsetting)
+ [databaseName](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.databasename)
+ [collectionName](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.collectionname)
+ [leaseConnectionStringSetting](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.leaseconnectionstringsetting)
+ [leaseDatabaseName](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.leasedatabasename)
+ [leaseCollectionName](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.leasecollectionname)
+ [createLeaseCollectionIfNotExists](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.createleasecollectionifnotexists)
+ [leasesCollectionThroughput](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.leasescollectionthroughput)
+ [leaseCollectionPrefix](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.leasecollectionprefix)
+ [feedPollDelay](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.feedpolldelay)
+ [leaseAcquireInterval](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.leaseacquireinterval)
+ [leaseExpirationInterval](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.leaseexpirationinterval)
+ [leaseRenewInterval](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.leaserenewinterval)
+ [checkpointInterval](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.checkpointinterval)
+ [checkpointDocumentCount](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.checkpointdocumentcount)
+ [maxItemsPerInvocation](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.maxitemsperinvocation)
+ [startFromBeginning](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.startfrombeginning)
+ [preferredLocations](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbtrigger.preferredlocations)

---
