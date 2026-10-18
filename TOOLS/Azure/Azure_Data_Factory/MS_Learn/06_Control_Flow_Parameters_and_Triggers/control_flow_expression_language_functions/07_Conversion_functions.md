---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/07_Conversion_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expressions and functions in Azure Data Factory and Azure Synapse Analytics - Conversion functions

[← Logical functions](<06_Logical_functions.md>) · [Math functions →](<08_Math_functions.md>) · section 7/93 of [Expressions and functions in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/93)** - This article provides information about expressions and functions that you can use in creating Azure Data Factory and Azure Synapse Analytics pipeline entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These functions are used to convert between each of the native types in the language:  

- string
- integer
- float
- boolean
- arrays
- dictionaries

| Conversion function | Task |
| ------------------- | ---- |
| [array](<_index.md>) | Return an array from a single specified input. For multiple inputs, see [createArray](<_index.md>). |
| [base64](<_index.md>) | Return the base64-encoded version for a string. |
| [base64ToBinary](<_index.md>) | Return the binary version for a base64-encoded string. |
| [base64ToString](<_index.md>) | Return the string version for a base64-encoded string. |
| [binary](<_index.md>) | Return the binary version for an input value. |
| [bool](<_index.md>) | Return the Boolean version for an input value. |
| [coalesce](<_index.md>) | Return the first non-null value from one or more parameters. |
| [createArray](<_index.md>) | Return an array from multiple inputs. |
| [dataUri](<_index.md>) | Return the data URI for an input value. |
| [dataUriToBinary](<_index.md>) | Return the binary version for a data URI. |
| [dataUriToString](<_index.md>) | Return the string version for a data URI. |
| [decodeBase64](<_index.md>) | Return the string version for a base64-encoded string. |
| [decodeDataUri](<_index.md>) | Return the binary version for a data URI. |
| [decodeUriComponent](<_index.md>) | Return a string that replaces escape characters with decoded versions. |
| [encodeUriComponent](<_index.md>) | Return a string that replaces URL-unsafe characters with escape characters. |
| [float](<_index.md>) | Return a floating point number for an input value. |
| [int](<_index.md>) | Return the integer version for a string. |
| [json](<_index.md>) | Return the JavaScript Object Notation (JSON) type value or object for a string or XML. |
| [string](<_index.md>) | Return the string version for an input value. |
| [uriComponent](<_index.md>) | Return the URI-encoded version for an input value by replacing URL-unsafe characters with escape characters. |
| [uriComponentToBinary](<_index.md>) | Return the binary version for a URI-encoded string. |
| [uriComponentToString](<_index.md>) | Return the string version for a URI-encoded string. |
| [xml](<_index.md>) | Return the XML version for a string. |
| [xpath](<_index.md>) | Check XML for nodes or values that match an XPath (XML Path Language) expression, and return the matching nodes or values. |
