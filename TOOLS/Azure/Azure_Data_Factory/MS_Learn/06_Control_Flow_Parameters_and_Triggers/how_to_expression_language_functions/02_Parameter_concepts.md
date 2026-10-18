---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/how_to_expression_language_functions/02_Parameter_concepts"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-expression-language-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use parameters, expressions, and functions in Azure Data Factory - Parameter concepts

[← Azure Data Factory UI and parameters](<01_Azure_Data_Factory_UI_and_paramete.md>) · [Expressions with parameters →](<03_Expressions_with_parameters.md>) · section 2/4 of [Use parameters, expressions, and functions in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - This How To article provides information about expressions and functions that you can use in creating data factory entities.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-expression-language-functions](https://learn.microsoft.com/en-us/azure/data-factory/how-to-expression-language-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use parameters to pass external values into pipelines, datasets, linked services, and data flows. For example, if you have a dataset that accesses folders in Azure Blob Storage, you can parameterize the folder path so that you can reuse the same dataset to access different folders each time the pipeline is run.

Parameters are similar to variables, but they differ in that parameters are external and therefore *passed into* pipelines, datasets, linked services, and data flows, whereas variables are *defined and used within* a pipeline. Parameters are read-only, whereas variables can be modified within a pipeline by using the Set Variable activity.

You can use parameters by themselves, or as part of expressions. And the value of a parameter can be a literal value or an expression that is evaluated at runtime.

For example:  
  
```json
"name": "value"
```

or  
  
```json
"name": "@pipeline().parameters.password"
```
