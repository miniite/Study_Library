---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_input/34_Annotations"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB input binding for Azure Functions 2.x and higher - Annotations

[← Decorators](<33_Decorators.md>) · [Configuration →](<35_Configuration.md>) · section 34/37 of [Azure Cosmos DB input binding for Azure Functions 2.x and higher](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 34/37)** - Learn to use the Azure Cosmos DB input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

From the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), use the `@CosmosDBInput` annotation on parameters that read from Azure Cosmos DB. The annotation supports the following properties:

+ [name](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbinput.name)
+ [connectionStringSetting](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbinput.connectionstringsetting)
+ [databaseName](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbinput.databasename)
+ [collectionName](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbinput.collectionname)
+ [dataType](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbinput.datatype)
+ [id](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbinput.id)
+ [partitionKey](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbinput.partitionkey)
+ [sqlQuery](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbinput.sqlquery)
