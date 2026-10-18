---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_expression_language_functions/38_Function_reference_div"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expressions and functions in Azure Data Factory and Azure Synapse Analytics - Function reference - ```div```

[← Function reference - ```decodeUriComponent```](<37_Function_reference_decodeUriCompon.md>) · [Function reference - ```encodeUriComponent``` →](<39_Function_reference_encodeUriCompon.md>) · section 38/93 of [Expressions and functions in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 38/93)** - This article provides information about expressions and functions that you can use in creating Azure Data Factory and Azure Synapse Analytics pipeline entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Return the result of dividing one number by another number. 

```
div(<dividend>, <divisor>)
```

The precise return type of the function depends on the types of its parameters &mdash; see examples for detail.

| Parameter | Required | Type | Description |
| --------- | -------- | ---- | ----------- |
| <*dividend*> | Yes | Integer or Float | The number to divide by the *divisor* |
| <*divisor*> | Yes | Integer or Float | The number that divides the *dividend*. A *divisor* value of zero causes an error at runtime. |
|||||

| Return value | Type | Description |
| ------------ | ---- | ----------- |
| <*quotient-result*> | Integer or Float | The result of dividing the first number by the second number |
||||

*Example 1*

These examples divide the number 9 by 2:

```
div(9, 2.0)
div(9.0, 2)
div(9.0, 2.0)
```

And all return this result: `4.5`

*Example 2*

This example also divides the number 9 by 2, but because both parameters are integers the remainder is discarded (integer division):

```
div(9, 2)
```

The expression returns the result `4`. To obtain the value of the remainder, use the [mod()](#mod) function.

<a name="encodeUriComponent"></a>
