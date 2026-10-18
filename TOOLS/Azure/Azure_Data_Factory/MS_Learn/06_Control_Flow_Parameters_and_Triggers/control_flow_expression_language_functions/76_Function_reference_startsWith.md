---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/76_Function_reference_startsWith"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expressions and functions in Azure Data Factory and Azure Synapse Analytics - Function reference - ```startsWith```

[← Function reference - ```startOfMonth```](<75_Function_reference_startOfMonth.md>) · [Function reference - ```string``` →](<77_Function_reference_string.md>) · section 76/93 of [Expressions and functions in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 76/93)** - This article provides information about expressions and functions that you can use in creating Azure Data Factory and Azure Synapse Analytics pipeline entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Check whether a string starts with a specific substring.
Return true when the substring is found, or return false when not found.
This function is not case-sensitive.

```
startsWith('<text>', '<searchText>')
```

| Parameter | Required | Type | Description |
| --------- | -------- | ---- | ----------- |
| <*text*> | Yes | String | The string to check |
| <*searchText*> | Yes | String | The starting string to find |
|||||

| Return value | Type | Description |
| ------------ | ---- | ----------- |
| true or false  | Boolean | Return true when the starting substring is found. Return false when not found. |
||||

*Example 1*

This example checks whether the "hello world"
string starts with the "hello" substring:

```
startsWith('hello world', 'hello')
```

And returns this result: `true`

*Example 2*

This example checks whether the "hello world"
string starts with the "greetings" substring:

```
startsWith('hello world', 'greetings')
```

And returns this result: `false`

<a name="string"></a>
