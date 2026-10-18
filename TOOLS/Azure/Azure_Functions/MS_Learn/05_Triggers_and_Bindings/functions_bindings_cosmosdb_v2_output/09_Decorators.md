---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_output/09_Decorators"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB output binding for Azure Functions 2.x and higher - Decorators

[← Attributes](<08_Attributes.md>) · [Annotations →](<10_Annotations.md>) · section 9/13 of [Azure Cosmos DB output binding for Azure Functions 2.x and higher](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/13)** - Learn to use the Azure Cosmos DB output binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Python v2 programming model._

For Python v2 functions defined using a decorator, the following properties on the `cosmos_db_output`:

| Property    | Description |
|-------------|-----------------------------|
|`arg_name` | The variable name used in function code that represents the list of documents with changes. |
|`database_name`  | The name of the Azure Cosmos DB database with the container being monitored. |
|`container_name`  | The name of the Azure Cosmos DB container being monitored. |
|`create_if_not_exists`  | A Boolean value that indicates whether the database and collection should be created if they do not exist. |
|`connection_string_setting` | The connection string of the Azure Cosmos DB being monitored. |

For Python functions defined by using *function.json*, see the [Configuration](#configuration) section.
