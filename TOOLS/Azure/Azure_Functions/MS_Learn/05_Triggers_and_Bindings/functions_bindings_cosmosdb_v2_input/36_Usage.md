---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_cosmosdb_v2_input/36_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Cosmos DB input binding for Azure Functions 2.x and higher - Usage

[← Configuration](<35_Configuration.md>) · [Connections →](<37_Connections.md>) · section 36/37 of [Azure Cosmos DB input binding for Azure Functions 2.x and higher](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 36/37)** - Learn to use the Azure Cosmos DB input binding in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-cosmosdb-v2-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Extension 4.x+**

When the function exits successfully, any changes made to the input document are automatically persisted.

**Functions 2.x+**

When the function exits successfully, any changes made to the input document are automatically persisted.

**Extension 4.x+**

When the function exits successfully, any changes made to the input document are automatically persisted.

**Functions 2.x+**

When the function exits successfully, any changes made to the input document are automatically persisted.

---

The parameter type supported by the Cosmos DB input binding depends on the Functions runtime version, the extension package version, and the C# modality used.

**Extension 4.x+**

See [Binding types](<../functions_bindings_cosmosdb_v2/04_Binding_types.md#binding-types>) for a list of supported types.

**Functions 2.x+**

See [Binding types](<../functions_bindings_cosmosdb_v2/04_Binding_types.md#binding-types>) for a list of supported types.

**Extension 4.x+**

When you want the function to process a single document, the Cosmos DB input binding can bind to the following types:

| Type | Description |
| --- | --- |
| JSON serializable types | Functions attempts to deserialize the JSON data of the document into a plain-old CLR object (POCO) type. |

When you want the function to process multiple documents from a query, the Cosmos DB input binding can bind to the following types:

| Type | Description |
| --- | --- |
| `IEnumerable<T>`where `T` is a JSON serializable type | An enumeration of entities returned by the query. Each entry represents one document. | 
| [CosmosClient]<sup>1</sup> | A client connected to the Cosmos DB account. | 
| [Database]<sup>1</sup> | A client connected to the Cosmos DB database. | 
| [Container]<sup>1</sup> | A client connected to the Cosmos DB container. | 

<sup>1</sup> To use these types, you need to reference [Microsoft.Azure.Functions.Worker.Extensions.CosmosDB 4.4.0 or later](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.CosmosDB/4.4.0) and the [common dependencies for SDK type bindings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#sdk-types).

[CosmosClient]: /dotnet/api/microsoft.azure.cosmos.cosmosclient
[Database]: /dotnet/api/microsoft.azure.cosmos.database
[Container]: /dotnet/api/microsoft.azure.cosmos.container

**Functions 2.x+**

See [Binding types](<../functions_bindings_cosmosdb_v2/04_Binding_types.md#binding-types>) for a list of supported types.

---

From the [Java functions runtime library](https://learn.microsoft.com/en-us/java/api/overview/azure/functions/runtime), the [@CosmosDBInput](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.cosmosdbinput) annotation exposes Azure Cosmos DB data to the function. This annotation can be used with native Java types, POJOs, or nullable values using `Optional<T>`.

**Model v4**

Access the document by using `context.extraInputs.get()`.

**Model v3**

Access the document by using `context.bindings.<name>` where `<name>` is the value specified in the `name` property of *function.json*.

---

Updates to documents are not made automatically upon function exit. To update documents in a function use an [output binding](<_index.md>). See the [PowerShell example](#example) for more detail.
Data is made available to the function via a `DocumentList` parameter. Changes made to the document are not automatically persisted.
Functions also support Python SDK type bindings for Azure Cosmos, which lets you work with data using these underlying SDK types:

+ [`ContainerProxy`](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-cosmosdb/samples/cosmosdb_samples_containerproxy/function_app.py)
+ [`CosmosClient`](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-cosmosdb/samples/cosmosdb_samples_cosmosclient/function_app.py)
+ [`DatabaseProxy`](https://github.com/Azure/azure-functions-python-extensions/blob/dev/azurefunctions-extensions-bindings-cosmosdb/samples/cosmosdb_samples_databaseproxy/function_app.py)

> **Important**
> > Support for CosmosDB SDK types for Python is in Preview and is only supported for the Python v2 programming model. For more information, see [SDK types in Python](<../../04_Languages_and_Development/functions_reference_python/_index.md>).
