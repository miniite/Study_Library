---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_blob_output/04_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-output"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Blob storage output binding for Azure Functions - Configuration

[← Decorators](<03_Decorators.md>) · [Usage →](<05_Usage.md>) · section 4/6 of [Azure Blob storage output binding for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to provide Azure Blob storage output binding data to an Azure Function.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-output](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-output); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

_Applies only to the Python v1 programming model._

**Model v4**

The following table explains the properties that you can set on the `options` object passed to the `output.storageBlob()` method.

| Property | Description |
|---------|------------------------|
|**path** | The path to the blob container. |
|**connection** | The name of an app setting or setting collection that specifies how to connect to Azure Blobs. See [Connections](#connections).|

**Model v3**

The following table explains the binding configuration properties that you set in the *function.json* file. 

| Property | Description |
|---------|------------------------|
|**type** | Must be set to `blob`. |
|**direction** | Must be set to `out` for an output binding. Exceptions are noted in the [usage](#usage) section. |
|**name** | The name of the variable that represents the blob in function code.  Set to `$return` to reference the function return value.|
|**path** | The path to the blob container. |
|**connection** | The name of an app setting or setting collection that specifies how to connect to Azure Blobs. See [Connections](#connections).|

---

The following table explains the binding configuration properties that you set in the *function.json* file. 

| Property | Description |
|---------|------------------------|
|**type** | Must be set to `blob`. |
|**direction** | Must be set to `out` for an output binding. Exceptions are noted in the [usage](#usage) section. |
|**name** | The name of the variable that represents the blob in function code.  Set to `$return` to reference the function return value.|
|**path** | The path to the blob container. |
|**connection** | The name of an app setting or setting collection that specifies how to connect to Azure Blobs. See [Connections](#connections).|

See the [Example section](#example) for complete examples.
