---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/34_Function_reference_dayOfYear"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expressions and functions in Azure Data Factory and Azure Synapse Analytics - Function reference - ```dayOfYear```

[← Function reference - ```dayOfWeek```](<33_Function_reference_dayOfWeek.md>) · [Function reference - decodeBase64 →](<35_Function_reference_decodeBase64.md>) · section 34/93 of [Expressions and functions in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 34/93)** - This article provides information about expressions and functions that you can use in creating Azure Data Factory and Azure Synapse Analytics pipeline entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Return the day of the year from a timestamp.

```
dayOfYear('<timestamp>')
```

| Parameter | Required | Type | Description |
| --------- | -------- | ---- | ----------- |
| <*timestamp*> | Yes | String | The string that contains the timestamp |
|||||

| Return value | Type | Description |
| ------------ | ---- | ----------- |
| <*day-of-year*> | Integer | The day of the year from the specified timestamp |
||||

*Example*

This example returns the number of the day of the year from this timestamp:

```
dayOfYear('2018-03-15T13:27:36Z')
```

And returns this result: `74`

<a name="decodeBase64"></a>
