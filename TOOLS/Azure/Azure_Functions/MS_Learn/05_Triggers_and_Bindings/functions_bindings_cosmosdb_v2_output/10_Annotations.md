---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_output/10_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB output binding for Azure Functions 2.x and higher - Annotations

[← Decorators](<09_Decorators.md>) · [Configuration →](<11_Configuration.md>) · section 10/13 of [Azure Cosmos DB output binding for Azure Functions 2.x and higher](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/13)** - Learn to use the Azure Cosmos DB output binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

From the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), use the `@CosmosDBOutput` annotation on parameters that write to Azure Cosmos DB. The annotation supports the following properties:

+ [name](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdboutput.name)
+ [connectionStringSetting](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdboutput.connectionstringsetting)
+ [databaseName](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdboutput.databasename)
+ [collectionName](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdboutput.collectionname)
+ [createIfNotExists](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdboutput.createifnotexists)
+ [dataType](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdboutput.datatype)
+ [partitionKey](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdboutput.partitionkey)
+ [preferredLocations](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdboutput.preferredlocations)
+ [useMultipleWriteLocations](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdboutput.usemultiplewritelocations)
