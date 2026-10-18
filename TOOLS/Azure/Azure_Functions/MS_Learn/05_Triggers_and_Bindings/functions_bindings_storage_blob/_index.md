---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_blob"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Blob storage bindings for Azure Functions overview

**Learn page, split into 6 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to use the Azure Blob storage trigger and bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions integrates with [Azure Storage](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/index.yml) via [triggers and bindings](<../functions_triggers_bindings/_index.md>). Integrating with Blob storage allows you to build functions that react to changes in blob data as well as read and write values.

| Action | Type |
|---------|---------|
| Run a function as blob storage data changes | [Trigger](<../functions_bindings_storage_blob_trigger/_index.md>) |
| Read blob storage data in a function | [Input binding](<../functions_bindings_storage_blob_input/_index.md>) |
| Allow a function to write blob storage data |[Output binding](<../functions_bindings_storage_blob_output/_index.md>) |

>**Important**
>Blob Storage bindings don't support [Premium Blob storage accounts](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/common/storage-account-overview#types-of-storage-accounts). You should instead use a Standard general-purpose v2 account.

## Sections (read in order)

1. [Install extension](<01_Install_extension.md>)
2. [Install bundle](<02_Install_bundle.md>)
3. [Binding types](<03_Binding_types.md>)
4. [SDK Binding Types](<04_SDK_Binding_Types.md>)
5. [host.json settings](<05_host_json_settings.md>)
6. [Next steps](<06_Next_steps.md>)
