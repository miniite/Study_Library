---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_table_output/02_Attributes"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Tables output bindings for Azure Functions - Attributes

[← Example](<01_Example.md>) · [Annotations →](<03_Annotations.md>) · section 2/7 of [Azure Tables output bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Understand how to use Azure Tables output bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both [in-process](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>) and [isolated worker process](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>) C# libraries use attributes to define the function. C# script instead uses a function.json configuration file as described in the [C# scripting guide](<../../04_Languages_and_Development/functions_reference_csharp/_index.md>).

**Isolated worker model**

In [C# class libraries](<../../04_Languages_and_Development/dotnet_isolated_process_guide/_index.md>), the `TableInputAttribute` supports the following properties:

| Attribute property |Description|
|---------|---------|
|**TableName** | The name of the table to which to write.| 
|**PartitionKey** | The partition key of the table entity to write. | 
|**RowKey** | The row key of the table entity to write. | 
|**Connection** | The name of an app setting or setting collection that specifies how to connect to the table service. See [Connections](#connections). |

**In-process model**

In [C# class libraries](<../../04_Languages_and_Development/functions_dotnet_class_library/_index.md>), the `TableAttribute` supports the following properties:

| Attribute property |Description|
|---------|---------|
|**TableName** | The name of the table to which to write.| 
|**PartitionKey** | The partition key of the table entity to write. | 
|**RowKey** | The row key of the table entity to write. | 
|**Connection** | The name of an app setting or setting collection that specifies how to connect to the table service. See [Connections](#connections). |

The attribute's constructor takes the table name. Use the attribute on an `out` parameter or on the return value of the function, as shown in the following example:

```csharp
[FunctionName("TableOutput")]
[return: Table("MyTable")]
public static MyPoco TableOutput(
    [HttpTrigger] dynamic input, 
    ILogger log)
{
    ...
}
```

You can set the `Connection` property to specify a connection to the table service, as shown in the following example:

```csharp
[FunctionName("TableOutput")]
[return: Table("MyTable", Connection = "StorageConnectionAppSetting")]
public static MyPoco TableOutput(
    [HttpTrigger] dynamic input, 
    ILogger log)
{
    ...
}
```

While the attribute takes a `Connection` property, you can also use the [StorageAccountAttribute](https://github.com/Azure/azure-webjobs-sdk/blob/master/src/Microsoft.Azure.WebJobs/StorageAccountAttribute.cs) to specify a storage account connection. You can do this when you need to use a different storage account than other functions in the library. The constructor takes the name of an app setting that contains a storage connection string. The attribute can be applied at the parameter, method, or class level. The following example shows class level and method level:

```csharp
[StorageAccount("ClassLevelStorageAppSetting")]
public static class AzureFunctions
{
    [FunctionName("StorageTrigger")]
    [StorageAccount("FunctionLevelStorageAppSetting")]
    public static void Run( //...
{
    ...
}
```

The storage account to use is determined in the following order:

* The trigger or binding attribute's `Connection` property.
* The `StorageAccount` attribute applied to the same parameter as the trigger or binding attribute.
* The `StorageAccount` attribute applied to the function.
* The `StorageAccount` attribute applied to the class.
* The default storage account for the function app, which is defined in the `AzureWebJobsStorage` application setting.

---
