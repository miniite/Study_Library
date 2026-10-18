---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/04_String_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expressions and functions in Azure Data Factory and Azure Synapse Analytics - String functions

[← Date functions](<03_Date_functions.md>) · [Collection functions →](<05_Collection_functions.md>) · section 4/93 of [Expressions and functions in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/93)** - This article provides information about expressions and functions that you can use in creating Azure Data Factory and Azure Synapse Analytics pipeline entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To work with strings, you can use these string functions and also some [collection functions](#collection-functions).  String functions work only on strings.

| String function | Task |
| --------------- | ---- |
| [concat](<_index.md>) | Combine two or more strings, and return the combined string. |
| [endsWith](<_index.md>) | Check whether a string ends with the specified substring. |
| [guid](<_index.md>) | Generate a globally unique identifier (GUID) as a string. |
| [indexOf](<_index.md>) | Return the starting position for a substring. |
| [lastIndexOf](<_index.md>) | Return the starting position for the last occurrence of a substring. |
| [replace](<_index.md>) | Replace a substring with the specified string, and return the updated string. |
| [split](<_index.md>) | Split a string at each occurrence of a specified delimiter, returning the resulting substrings as elements of an array. |
| [startsWith](<_index.md>) | Check whether a string starts with a specific substring. |
| [substring](<_index.md>) | Return characters from a string, starting from the specified position. |
| [toLower](<_index.md>) | Return a string in lowercase format. |
| [toUpper](<_index.md>) | Return a string in uppercase format. |
| [trim](<_index.md>) | Remove leading and trailing whitespace from a string, and return the updated string. |
