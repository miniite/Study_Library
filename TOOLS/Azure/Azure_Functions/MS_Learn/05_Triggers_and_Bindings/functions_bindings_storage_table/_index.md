---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings/functions_bindings_storage_table"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/05_Triggers_and_Bindings"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Tables bindings for Azure Functions

**Learn page, split into 3 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand how to use Azure Tables bindings in Azure Functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Functions integrates with [Azure Tables](https://learn.microsoft.com/en-us/azure/cosmos-db/table/introduction) via [triggers and bindings](<../functions_triggers_bindings/_index.md>). Integrating with Azure Tables allows you to build functions that read and write data using [Azure Cosmos DB for Table](https://learn.microsoft.com/en-us/azure/cosmos-db/table/introduction) and [Azure Table Storage](https://learn.microsoft.com/en-us/azure/azure-functions/../storage/tables/table-storage-overview).

| Action | Type |
|---------|---------|
| Read table data in a function | [Input binding](<../functions_bindings_storage_table_input/_index.md>) |
| Allow a function to write table data |[Output binding](<../functions_bindings_storage_table_output/_index.md>) |

## Sections (read in order)

1. [Install extension](<01_Install_extension.md>)
2. [Install bundle](<02_Install_bundle.md>)
3. [Binding types](<03_Binding_types.md>)
