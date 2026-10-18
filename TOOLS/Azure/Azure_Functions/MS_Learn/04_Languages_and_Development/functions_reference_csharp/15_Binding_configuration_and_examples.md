---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development/functions_reference_csharp/15_Binding_configuration_and_examples"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/04_Languages_and_Development"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions legacy C# script (.csx) developer reference - Binding configuration and examples - Blob trigger

[← Convert a C# script app to a C# project](<14_Convert_a_C_script_app_to_a_C_proj.md>) · [Binding configuration and examples - Blob input →](<16_Binding_configuration_and_examples.md>) · section 15/48 of [Azure Functions legacy C# script (.csx) developer reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/48)** - Understand how to develop Azure Functions using C# script.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-csharp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains the binding configuration properties for C# script that you set in the *function.json* file.

|function.json property | Description|
|---------|----------------------|
|**type** | Must be set to `blobTrigger`. This property is set automatically when you create the trigger in the Azure portal.|
|**direction** | Must be set to `in`. This property is set automatically when you create the trigger in the Azure portal. |
|**name** | The name of the variable that represents the blob in function code. |
|**path** | The [container](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/storage-blobs-introduction#blob-storage-resources) to monitor.  May be a [blob name pattern](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/10_Blob_name_patterns.md#blob-name-patterns>). |
|**connection** | The name of an app setting or setting collection that specifies how to connect to Azure Blobs. See [Connections](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/09_Connections.md#connections>).|

The following example shows a blob trigger definition in a *function.json* file and code that uses the binding. The function writes a log when a blob is added or updated in the `samples-workitems` [container](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/blobs/storage-blobs-introduction#blob-storage-resources).

Here's the binding data in the *function.json* file:

```json
{
    "disabled": false,
    "bindings": [
        {
            "name": "myBlob",
            "type": "blobTrigger",
            "direction": "in",
            "path": "samples-workitems/{name}",
            "connection":"MyStorageAccountAppSetting"
        }
    ]
}
```

The string `{name}` in the blob trigger path `samples-workitems/{name}` creates a [binding expression](<../../05_Triggers_and_Bindings/functions_bindings_expressions_patterns/_index.md>) that you can use in function code to access the file name of the triggering blob. For more information, see [Blob name patterns](<../../05_Triggers_and_Bindings/functions_bindings_storage_blob_trigger/10_Blob_name_patterns.md#blob-name-patterns>).

Here's C# script code that binds to a `Stream`:

```cs
public static void Run(Stream myBlob, string name, ILogger log)
{
   log.LogInformation($"C# Blob trigger function Processed blob\n Name:{name} \n Size: {myBlob.Length} Bytes");
}
```

Here's C# script code that binds to a `CloudBlockBlob`:

```cs
#r "Microsoft.WindowsAzure.Storage"

using Microsoft.WindowsAzure.Storage.Blob;

public static void Run(CloudBlockBlob myBlob, string name, ILogger log)
{
    log.LogInformation($"C# Blob trigger function Processed blob\n Name:{name}\nURI:{myBlob.StorageUri}");
}
```
