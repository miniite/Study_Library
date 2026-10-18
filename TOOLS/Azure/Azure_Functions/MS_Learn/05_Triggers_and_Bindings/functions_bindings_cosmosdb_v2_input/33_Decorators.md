---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_input/33_Decorators"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB input binding for Azure Functions 2.x and higher - Decorators

[← Attributes](<32_Attributes.md>) · [Annotations →](<34_Annotations.md>) · section 33/37 of [Azure Cosmos DB input binding for Azure Functions 2.x and higher](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 33/37)** - Learn to use the Azure Cosmos DB input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Python v2 programming model._

Python v2 functions are defined using the `cosmos_db_input` decorator, which supports these properties, depending on the extension version:

**Extension 4.x+**

| Property    | Description |
|-------------|-----------------------------|
|`arg_name` | The variable name used in function code that represents the list of documents with changes. |
|`database_name`  | The name of the Azure Cosmos DB database with the collection being monitored. |
|`container_name`  | The name of the Azure Cosmos DB collection being monitored. |
|`connection` | The connection string of the Azure Cosmos DB being monitored. |
|`partition_key` | The partition key of the Azure Cosmos DB being monitored. |
|`id` | The ID of the document to retrieve. |

**Functions 2.x+**

| Property    | Description |
|-------------|-----------------------------|
|`arg_name` | The variable name used in function code that represents the list of documents with changes. |
|`database_name`  | The name of the Azure Cosmos DB database with the collection being monitored. |
|`collection_name`  | The name of the Azure Cosmos DB collection being monitored. |
|`connection_string_setting` | The connection string of the Azure Cosmos DB being monitored. |
|`partition_key` | The partition key of the Azure Cosmos DB being monitored. |
|`id` | The ID of the document to retrieve. |

---

For Python functions defined by using *function.json*, see the [Configuration](#configuration) section.
