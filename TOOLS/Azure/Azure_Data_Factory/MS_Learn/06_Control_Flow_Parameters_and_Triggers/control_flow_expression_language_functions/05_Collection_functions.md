---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/05_Collection_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expressions and functions in Azure Data Factory and Azure Synapse Analytics - Collection functions

[← String functions](<04_String_functions.md>) · [Logical functions →](<06_Logical_functions.md>) · section 5/93 of [Expressions and functions in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/93)** - This article provides information about expressions and functions that you can use in creating Azure Data Factory and Azure Synapse Analytics pipeline entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To work with collections, generally arrays, strings,
and sometimes, dictionaries, you can use these collection functions.

| Collection function | Task |
| ------------------- | ---- |
| [contains](<_index.md>) | Check whether a collection has a specific item. |
| [empty](<_index.md>) | Check whether a collection is empty. |
| [first](<_index.md>) | Return the first item from a collection. |
| [intersection](<_index.md>) | Return a collection that has *only* the common items across the specified collections. |
| [join](<_index.md>) | Return a string that has *all* the items from an array, separated by the specified character. |
| [last](<_index.md>) | Return the last item from a collection. |
| [length](<_index.md>) | Return the number of items in a string or array. |
| [skip](<_index.md>) | Remove items from the front of a collection, and return *all the other* items. |
| [take](<_index.md>) | Return items from the front of a collection. |
| [union](<_index.md>) | Return a collection that has *all* the items from the specified collections. |
