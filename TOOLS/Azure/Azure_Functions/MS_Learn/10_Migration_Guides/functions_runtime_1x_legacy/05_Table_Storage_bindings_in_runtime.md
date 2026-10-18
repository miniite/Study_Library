---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides/functions_runtime_1x_legacy/05_Table_Storage_bindings_in_runtime"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/10_Migration_Guides"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions runtime 1.x legacy reference - Table Storage bindings in runtime 1.x

[← Bindings included in runtime 1.x](<04_Bindings_included_in_runtime_1_x.md>) · [Event Hubs bindings in runtime 1.x →](<06_Event_Hubs_bindings_in_runtime_1_x.md>) · section 5/10 of [Azure Functions runtime 1.x legacy reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Review historical behavior and reference resources for apps that use the retired Azure Functions runtime 1.x.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy](https://learn.microsoft.com/en-us/azure/azure-functions/functions-runtime-1x-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Runtime 1.x exposed types from the deprecated [Microsoft.WindowsAzure.Storage.Table](https://learn.microsoft.com/en-us/dotnet/api/microsoft.windowsazure.storage.table) namespace. Newer types from [Azure.Data.Tables](https://learn.microsoft.com/en-us/dotnet/api/azure.data.tables) require the Azure Tables extension and runtime 4.x.

### Input examples

The following C# function reads a single table row. For every message sent to the queue, the function is triggered. The row key value `{queueTrigger}` binds the row key to the message metadata, which is the message string.

```csharp
public class TableStorage
{
	public class MyPoco
	{
		public string PartitionKey { get; set; }
		public string RowKey { get; set; }
		public string Text { get; set; }
	}

	[FunctionName("TableInput")]
	public static void TableInput(
		[QueueTrigger("table-items")] string input,
		[Table("MyTable", "MyPartition", "{queueTrigger}")] MyPoco poco,
		ILogger log)
	{
		log.LogInformation($"PK={poco.PartitionKey}, RK={poco.RowKey}, Text={poco.Text}");
	}
}
```

The following C# function reads multiple table rows where the `MyPoco` class derives from `TableEntity`.

```csharp
public class TableStorage
{
	public class MyPoco : TableEntity
	{
		public string Text { get; set; }
	}

	[FunctionName("TableInput")]
	public static void TableInput(
		[QueueTrigger("table-items")] string input,
		[Table("MyTable", "MyPartition")] IQueryable<MyPoco> pocos,
		ILogger log)
	{
		foreach (MyPoco poco in pocos)
		{
			log.LogInformation($"PK={poco.PartitionKey}, RK={poco.RowKey}, Text={poco.Text}");
		}
	}
}
```

### Input usage

To return a specific entity by key, use a binding parameter that derives from [TableEntity](https://learn.microsoft.com/en-us/dotnet/api/microsoft.windowsazure.storage.table.tableentity). The specific `TableName`, `PartitionKey`, and `RowKey` are used to try to get a specific entity from the table.

To execute queries that return multiple entities, bind to an `IQueryable<T>` of a type that inherits from [TableEntity](https://learn.microsoft.com/en-us/dotnet/api/microsoft.windowsazure.storage.table.tableentity).

### Output usage

The following types are supported for `out` parameters and return types:

- A plain-old CLR object (POCO) that includes the `PartitionKey` and `RowKey` properties. You can accompany these properties by implementing `ITableEntity` or inheriting `TableEntity`.
- `ICollector<T>` or `IAsyncCollector<T>` where `T` includes the `PartitionKey` and `RowKey` properties. You can accompany these properties by implementing `ITableEntity` or inheriting `TableEntity`.

You can also bind to `CloudTable` [from the Storage SDK](https://learn.microsoft.com/en-us/dotnet/api/microsoft.windowsazure.storage.table.cloudtable) as a method parameter. You can then use that object to write to the table.
