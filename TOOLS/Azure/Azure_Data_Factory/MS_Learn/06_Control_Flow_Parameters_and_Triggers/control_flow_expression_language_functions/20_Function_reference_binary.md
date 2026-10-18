---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/20_Function_reference_binary"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expressions and functions in Azure Data Factory and Azure Synapse Analytics - Function reference - ```binary```

[← Function reference - base64ToString](<19_Function_reference_base64ToString.md>) · [Function reference - ```bool``` →](<21_Function_reference_bool.md>) · section 20/93 of [Expressions and functions in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/93)** - This article provides information about expressions and functions that you can use in creating Azure Data Factory and Azure Synapse Analytics pipeline entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Return the binary version for a string.

```
binary('<value>')
```

| Parameter | Required | Type | Description |
| --------- | -------- | ---- | ----------- |
| <*value*> | Yes | String | The string to convert |
|||||

| Return value | Type | Description |
| ------------ | ---- | ----------- |
| <*binary-for-input-value*> | String | The binary version for the specified string |
||||

*Example*

This example converts the "hello" string to a binary string:

```
binary('hello')
```

And returns this result:

`"0110100001100101011011000110110001101111"`

<a name="bool"></a>
