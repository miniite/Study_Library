---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_table_input/07_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Tables input bindings for Azure Functions - Usage

[← Connections](<06_Connections.md>) · [overview ↑](<_index.md>) · section 7/7 of [Azure Tables input bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Understand how to use Azure Tables input bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The usage of the binding depends on the extension package version, and the C# modality used in your function app, which can be one of the following:

**Isolated worker model**

An isolated worker process class library compiled C# function runs in a process isolated from the runtime.

**In-process model**

An in-process class library is a compiled C# function that runs in the same process as the Functions runtime.
 
---

Choose a version to see usage details for the mode and version. 

**Azure Tables extension**

To return a specific entity by key, use a binding parameter that derives from [TableEntity](https://learn.microsoft.com/en-us/dotnet/api/azure.data.tables.tableentity).  

To execute queries that return multiple entities, bind to a [TableClient] object. You can then use this object to create and execute queries against the bound table. Note that [TableClient] and related APIs belong to the [Azure.Data.Tables](https://learn.microsoft.com/en-us/dotnet/api/azure.data.tables) namespace.

**Combined Azure Storage extension**

To return a specific entity by key, use a binding parameter that derives from [TableEntity](https://learn.microsoft.com/en-us/dotnet/api/azure.data.tables.tableentity).  

To execute queries that return multiple entities, bind to a [CloudTable] object. You can then use this object to create and execute queries against the bound table. Note that [CloudTable] and related APIs belong to the [Microsoft.Azure.Cosmos.Table](https://learn.microsoft.com/en-us/dotnet/api/microsoft.azure.cosmos.table) namespace.  

**Azure Tables extension**

When working with a single table entity, the Azure Tables input binding can bind to the following types:

| Type | Description |
| --- | --- |
| A JSON serializable type that implements [ITableEntity]  | Functions attempts to deserialize the entity into a plain-old CLR object (POCO) type. The type must implement [ITableEntity] or have a string `RowKey` property and a string `PartitionKey` property. |
| [TableEntity]<sup>1</sup> | The entity as a dictionary-like type. |

When working with multiple entities from a query, the Azure Tables input binding can bind to the following types:

| Type | Description |
| --- | --- |
| `IEnumerable<T>` where `T` implements [ITableEntity]  | An enumeration of entities returned by the query. Each entry represents one entity. The type `T` must implement [ITableEntity] or have a string `RowKey` property and a string `PartitionKey` property.|
| [TableClient]<sup>1</sup> | A client connected to the table. This offers the most control for processing the table and can be used to write to it if the connection has sufficient permission.|

<sup>1</sup> To use these types, you need to reference [Microsoft.Azure.Functions.Worker.Extensions.Tables 1.2.0 or later](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Tables/1.2.0) and the [common dependencies for SDK type bindings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#sdk-types).

[ITableEntity]: /dotnet/api/azure.data.tables.itableentity
[TableClient]: /dotnet/api/azure.data.tables.tableclient
[TableEntity]: /dotnet/api/azure.data.tables.tableentity

**Combined Azure Storage extension**

To return a specific entity by key, use a plain-old CLR object (POCO). The specific `TableName`, `PartitionKey`, and `RowKey` are used to try and get a specific entity from the table.

 When returning multiple entities as an [`IEnumerable<T>`], you can instead use `Take` and `Filter` properties to restrict the result set.

---

The [TableInput](https://learn.microsoft.com/en-us/java/api/com.microsoft.azure.functions.annotation.tableinput) attribute gives you access to the table row that triggered the function.
**Model v4**

Get the input row data by using `context.extraInputs.get()`.

**Model v3**

Get the input row data by using `context.bindings.<name>` where `<name>` is the value specified in the `name` property of *function.json*.

---
Data is passed to the input parameter as specified by the `name` key in the *function.json* file. Specifying The `partitionKey` and `rowKey` allows you to filter to specific records. 
Table data is passed to the function as a JSON string. De-serialize the message by calling `json.loads` as shown in the input [example](#example).

For specific usage details, see [Example](#example).

## Next steps

* [Write table data from a function](<../functions_bindings_storage_table_output/_index.md>)

[TableInputAttribute]: /dotnet/api/microsoft.azure.webjobs.tableinputattribute
[CloudTable]: /dotnet/api/microsoft.azure.cosmos.table.cloudtable
[TableEntity]: /dotnet/api/azure.data.tables.tableentity
[`IQueryable<T>`]: /dotnet/api/system.linq.iqueryable-1
[`IEnumerable<T>`]: /dotnet/api/system.collections.generic.ienumerable-1
