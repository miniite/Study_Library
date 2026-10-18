---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_blob_input/05_Usage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Blob storage input binding for Azure Functions - Usage

[← Configuration](<04_Configuration.md>) · [Connections →](<06_Connections.md>) · section 5/6 of [Azure Blob storage input binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to read and work with blob data from Azure Blob storage containers in your function code using an input binding.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The binding types supported by Blob input depend on the extension package version and the C# modality used in your function app. 

**Isolated process**

When you want the function to process a single blob, the blob input binding can bind to the following types:

| Type | Description |
| --- | --- |
| `string` | The blob content as a string. Use when the blob content is simple text. |
| `byte[]` | The bytes of the blob content. |
| JSON serializable types | When a blob contains JSON data, Functions tries to deserialize the JSON data into a plain-old CLR object (POCO) type. |
| [Stream]<sup>1</sup> | An input stream of the blob content. |
| [BlobClient]<sup>1</sup>,<br/>[BlockBlobClient]<sup>1</sup>,<br/>[PageBlobClient]<sup>1</sup>,<br/>[AppendBlobClient]<sup>1</sup>,<br/>[BlobBaseClient]<sup>1</sup> | A client connected to the blob. This set of types offers the most control for processing the blob and can be used to write back to it if the connection has sufficient permission. |

When you want the function to process multiple blobs from a container, the blob input binding can bind to the following types:

| Type | Description |
| --- | --- |
| `T[]` or `List<T>` where `T` is one of the single blob input binding types | An array or list of multiple blobs. Each entry represents one blob from the container. You can also bind to any interfaces implemented by these types, such as `IEnumerable<T>`. |
| [BlobContainerClient]<sup>1</sup> | A client connected to the container. This type offers the most control for processing the container and can be used to write to it if the connection has sufficient permission.|

<sup>1</sup> To use these types, you need to reference [Microsoft.Azure.Functions.Worker.Extensions.Storage.Blobs 6.0.0 or later](https://www.nuget.org/packages/Microsoft.Azure.Functions.Worker.Extensions.Storage.Blobs/6.0.0) and the [common dependencies for SDK type bindings](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/dotnet-isolated-process-guide#sdk-types).

[Stream]: /dotnet/api/system.io.stream

[BlobClient]: /dotnet/api/azure.storage.blobs.blobclient
[BlockBlobClient]: /dotnet/api/azure.storage.blobs.specialized.blockblobclient
[PageBlobClient]: /dotnet/api/azure.storage.blobs.specialized.pageblobclient
[AppendBlobClient]: /dotnet/api/azure.storage.blobs.specialized.appendblobclient
[BlobBaseClient]: /dotnet/api/azure.storage.blobs.specialized.blobbaseclient
[BlobContainerClient]: /dotnet/api/azure.storage.blobs.blobcontainerclient

**In-process**

See [Binding types](<../functions_bindings_storage_blob/03_Binding_types.md#binding-types>) for a list of supported types.

---

Binding to `string`, or `Byte[]` is only recommended when the blob size is small, since the entire blob contents are loaded into memory. For most blobs, use a `Stream` or `BlobClient` type. For more information, see [Concurrency and memory usage](<../functions_bindings_storage_blob_trigger/13_Memory_usage_and_concurrency.md#memory-usage-and-concurrency>).

You can also use the [StorageAccountAttribute](https://github.com/Azure/azure-webjobs-sdk/blob/master/src/Microsoft.Azure.WebJobs/StorageAccountAttribute.cs) to specify the storage account to use. You can do this when you need to use a different storage account than other functions in the library. The constructor takes the name of an app setting that contains a storage connection string. The attribute can be applied at the parameter, method, or class level. The following example shows class level and method level:

  ```csharp
  [StorageAccount("ClassLevelStorageAppSetting")]
  public static class AzureFunctions
  {
      [FunctionName("BlobTrigger")]
      [StorageAccount("FunctionLevelStorageAppSetting")]
      public static void Run( //...
  {
      ....
  }
  ```

The storage account to use is determined in the following order:

- The `BlobTrigger` attribute's `Connection` property.
- The `StorageAccount` attribute applied to the same parameter as the `BlobTrigger` attribute.
- The `StorageAccount` attribute applied to the function.
- The `StorageAccount` attribute applied to the class.
- The default storage account for the function app, which is defined in the `AzureWebJobsStorage` application setting.

The `@BlobInput` attribute gives you access to the blob that triggered the function. If you use a byte array with the attribute, set `dataType` to `binary`. Refer to the [input example](#example) for details.

**Model v4**

Access the blob data by using `context.extraInputs.get()`.

**Model v3**

Access the blob data by using `context.bindings.<name>` where `<name>` is the value specified in the `name` property of *function.json*.

---
Access the blob data via a parameter that matches the name designated by binding's name parameter in the _function.json_ file.
Access blob data via the parameter typed as [InputStream](https://learn.microsoft.com/en-us/python/api/azure-functions/azure.functions.inputstream). Refer to the [input example](#example) for details.

Functions also supports Python SDK type bindings for Azure Blob storage, which lets you work with blob data using these underlying SDK types:

+ [`BlobClient`](https://learn.microsoft.com/en-us/python/api/azure-storage-blob/azure.storage.blob.blobclient)
+ [`ContainerClient`](https://learn.microsoft.com/en-us/python/api/azure-storage-blob/azure.storage.blob.containerclient)
+ [`StorageStreamDownloader`](https://learn.microsoft.com/en-us/python/api/azure-storage-blob/azure.storage.blob.storagestreamdownloader)

> **Note**
> Only synchronous SDK types are supported.

> **Important**
> SDK types support for Python is generally available and is only supported for the Python v2 programming model. For more information, see [SDK types in Python](<../../04_Languages_and_Development/functions_reference_python/_index.md>).
