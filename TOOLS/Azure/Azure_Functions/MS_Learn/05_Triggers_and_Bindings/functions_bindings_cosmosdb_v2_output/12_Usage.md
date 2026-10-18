---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_output/12_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB output binding for Azure Functions 2.x and higher - Usage

[← Configuration](<11_Configuration.md>) · [Connections →](<13_Connections.md>) · section 12/13 of [Azure Cosmos DB output binding for Azure Functions 2.x and higher](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/13)** - Learn to use the Azure Cosmos DB output binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

By default, when you write to the output parameter in your function, a document is created in your database. You should specify the document ID of the output document by specifying the `id` property in the JSON object passed to the output parameter.

> **Note**
> When you specify the ID of an existing document, it gets overwritten by the new output document.

The output function parameter must be defined as `func.Out[func.Document]`. Refer to the [output example](#example) for details.

The parameter type supported by the Cosmos DB output binding depends on the Functions runtime version, the extension package version, and the C# modality used.

**Extension 4.x+**

See [Binding types](<../functions_bindings_cosmosdb_v2/04_Binding_types.md#binding-types>) for a list of supported types.

**Functions 2.x+**

See [Binding types](<../functions_bindings_cosmosdb_v2/04_Binding_types.md#binding-types>) for a list of supported types.

**Extension 4.x+**

When you want the function to write to a single document, the Cosmos DB output binding can bind to the following types:

| Type | Description |
| --- | --- |
| JSON serializable types | An object representing the JSON content of a document. Functions attempts to serialize a plain-old CLR object (POCO) type into JSON data. |

When you want the function to write to multiple documents, the Cosmos DB output binding can bind to the following types:

| Type | Description |
| --- | --- |
| `T[]` where `T` is JSON serializable type | An array containing multiple documents. Each entry represents one document. | 

For other output scenarios, create and use a [CosmosClient] with other types from [Microsoft.Azure.Cosmos] directly. See [Register Azure clients](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#register-azure-clients) for an example of using dependency injection to create a client type from the Azure SDK.

[Microsoft.Azure.Cosmos]: /dotnet/api/microsoft.azure.cosmos
[CosmosClient]: /dotnet/api/microsoft.azure.cosmos.cosmosclient

**Functions 2.x+**

See [Binding types](<../functions_bindings_cosmosdb_v2/04_Binding_types.md#binding-types>) for a list of supported types.

---
