---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_table_input/05_Configuration"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-input"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Tables input bindings for Azure Functions - Configuration

[← Configuration](<04_Configuration.md>) · [Connections →](<06_Connections.md>) · section 5/7 of [Azure Tables input bindings for Azure Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Understand how to use Azure Tables input bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-input](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table-input); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table explains the binding configuration properties that you set in the *function.json* file.

|function.json property | Description|
|---------|----------------------|
|**type** |  Must be set to `table`. This property is set automatically when you create the binding in the Azure portal.|
|**direction** |  Must be set to `in`. This property is set automatically when you create the binding in the Azure portal. |
|**name** |  The name of the variable that represents the table or entity in function code. | 
|**tableName** |  The name of the table.| 
|**partitionKey** | Optional. The partition key of the table entity to read. | 
|**rowKey** |Optional. The row key of the table entity to read. Can't be used with `take` or `filter`.| 
|**take** | Optional. The maximum number of entities to return. Can't be used with `rowKey`. |
|**filter** | Optional. An OData filter expression for the entities to return from the table. Can't be used with `rowKey`.| 
|**connection** | The name of an app setting or setting collection that specifies how to connect to the table service. See [Connections](#connections). |

When you're developing locally, add your application settings in the [local.settings.json file](https://learn.microsoft.com/en-us/azure/azure-functions/../../articles/azure-functions/functions-develop-local#local-settings-file) in the `Values` collection.
