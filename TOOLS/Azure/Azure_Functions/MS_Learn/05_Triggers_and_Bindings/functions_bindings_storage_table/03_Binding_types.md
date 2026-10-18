---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_table/03_Binding_types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Tables bindings for Azure Functions - Binding types

[← Install bundle](<02_Install_bundle.md>) · [overview ↑](<_index.md>) · section 3/3 of [Azure Tables bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Understand how to use Azure Tables bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The binding types supported for .NET depend on both the extension version and C# execution mode, which can be one of the following: 
   
**Isolated worker model**

An isolated worker process class library compiled C# function runs in a process isolated from the runtime.  

**In-process model**

An in-process class library is a compiled C# function runs in the same process as the Functions runtime.
 
---

Choose a version to see binding type details for the mode and version.

**Azure Tables extension**

The Azure Tables extension supports parameter types according to the table below.

| Binding scenario | Parameter types |
|-|-|
| Table input (single entity) | A type deriving from [ITableEntity] |
| Table input (multiple entities from query) | `IEnumerable<T>` where `T` derives from [ITableEntity]<br/>[TableClient] |
| Table output (single entity) | A type deriving from [ITableEntity] |
| Table output (multiple entities) | [TableClient]<br/>`ICollector<T>` or `IAsyncCollector<T>` where `T` implements `ITableEntity` |

**Combined Azure Storage extension**

Earlier versions of the extension exposed types from the now deprecated [Microsoft.Azure.Cosmos.Table] namespace. Newer types from [Azure.Data.Tables] are exclusive to the **Azure Tables extension**.

This version of the extension supports parameter types according to the table below.

| Binding scenario | Parameter types |
|-|-|
| Table input | A plain old CLR object (POCO) representing the entity<br/>[CloudTable] |
| Table output | A plain old CLR object (POCO) representing the entity<br/>[CloudTable] |

**Azure Tables extension**

The isolated worker process supports parameter types according to the tables below. Support for binding to types from [Azure.Data.Tables] is in preview.

**Azure Tables input binding**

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

**Azure Tables output binding**

When you want the function to write to a single entity, the Azure Tables output binding can bind to the following types:

| Type | Description |
| --- | --- |
| A JSON serializable type that implements [ITableEntity]  | Functions attempts to serialize a plain-old CLR object (POCO) type as the entity. The type must implement [ITableEntity] or have a string `RowKey` property and a string `PartitionKey` property. |

When you want the function to write to multiple entities, the Azure Tables output binding can bind to the following types:

| Type | Description |
| --- | --- |
| `T[]` where `T` is one of the single entity types | An array containing multiple entities. Each entry represents one entity. | 

For other output scenarios, create and use a [TableClient] with other types from [Azure.Data.Tables] directly. See [Register Azure clients](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#register-azure-clients) for an example of using dependency injection to create a client type from the Azure SDK.

[Azure.Data.Tables]: /dotnet/api/azure.data.tables
[TableClient]: /dotnet/api/azure.data.tables.tableclient

**Combined Azure Storage extension**

Earlier versions of extensions in the isolated worker process only support binding to plain-old CLR object (POCO) types. Additional options are available to the **Azure Tables extension**.

---

[ITableEntity]: /dotnet/api/azure.data.tables.itableentity
[TableClient]: /dotnet/api/azure.data.tables.tableclient

[CloudTable]: /dotnet/api/microsoft.azure.cosmos.table.cloudtable

## Next steps

- [Read table data when a function runs](<../functions_bindings_storage_table_input/_index.md>)
- [Write table data from a function](<../functions_bindings_storage_table_output/_index.md>)

[Azure.Data.Tables]: /dotnet/api/azure.data.tables

[Microsoft.Azure.Cosmos.Table]: /dotnet/api/microsoft.azure.cosmos.table

[storage-4.x]: https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.Storage/4.0.5
[table-api-package]: https://www.nuget.org/packages/Microsoft.Azure.WebJobs.Extensions.Tables/

[Update your extensions]: ./functions-bindings-register.md

[C# scripting]: ./functions-reference-csharp.md
