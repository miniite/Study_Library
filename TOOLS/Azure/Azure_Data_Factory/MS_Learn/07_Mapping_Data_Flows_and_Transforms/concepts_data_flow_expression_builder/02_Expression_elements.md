---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_expression_builder/02_Expression_elements"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-expression-builder"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build expressions in mapping data flow - Expression elements

[← Open Expression Builder](<01_Open_Expression_Builder.md>) · [String interpolation →](<03_String_interpolation.md>) · section 2/4 of [Build expressions in mapping data flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Build expressions by using Expression Builder in mapping data flows in Azure Data Factory and Azure Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-expression-builder](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-expression-builder); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In mapping data flows, expressions can be composed of column values, parameters, functions, local variables, operators, and literals. These expressions must evaluate to a Spark data type such as string, boolean, or integer.

![Expression elements](<../../_media/expression_elements_02ad9a.png>)

### Functions

Mapping data flows has built-in functions and operators that can be used in expressions. For a list of available functions, see the [mapping data flow language reference](<../data_transformation_functions.md>).

### User Defined Functions (Preview)
Mapping data flows supports the creation and use of user defined functions. To see how to create and use user defined functions see [user defined functions](<../concepts_data_flow_udf.md>).

#### Address array indexes

When you're dealing with columns or functions that return array types, use brackets ([]) to access a specific element. If the index doesn't exist, the expression evaluates into NULL.

![Expression Builder array](<../../_media/expression_array_ee4dd3.png>)

> **Important**
> In mapping data flows, arrays are one-based meaning the first element is referenced by index one. For example, myArray[1] will access the first element of an array called 'myArray'.

### Input schema

If your data flow uses a defined schema in any of its sources, you can reference a column by name in many expressions. If you're utilizing schema drift, you can reference columns explicitly using the `byName()` or `byNames()` functions or match using column patterns.

#### Column names with special characters

When you have column names that include special characters or spaces, surround the name with curly braces to reference them in an expression.

`{[dbo].this_is my complex name$$$}`

### Parameters

Parameters are values that are passed into a data flow at run time from a pipeline. To reference a parameter, either select the parameter from the **Expression elements** view or reference it with a dollar sign in front of its name. For example, a parameter called parameter1 is referenced by `$parameter1`. To learn more, see [parameterizing mapping data flows](<../../06_Control_Flow_Parameters_and_Triggers/parameters_data_flow.md>). 

### Cached lookup

A cached lookup allows you to do an inline lookup of the output of a cached sink. There are two functions available to use on each sink, `lookup()` and `outputs()`. The syntax to reference these functions is `cacheSinkName#functionName()`. For more information, see [cache sinks](<../data_flow_sink/04_Cache_sink.md#cache-sink>).

`lookup()` takes in the matching columns in the current transformation as parameters and returns a complex column equal to the row matching the key columns in the cache sink. The complex column returned contains a subcolumn for each column mapped in the cache sink. For example, if you had an error code cache sink `errorCodeCache` that had a key column matching on the code and a column called `Message`. Calling `errorCodeCache#lookup(errorCode).Message` would return the message corresponding with the code passed in. 

`outputs()` takes no parameters and  returns the entire cache sink as an array of complex columns. This can't be called if key columns are specified in the sink and should only be used if there's a few rows in the cache sink. A common use case is appending the max value of an incrementing key. If a cached single aggregated row `CacheMaxKey` contains a column `MaxKey`, you can reference the first value by calling `CacheMaxKey#outputs()[1].MaxKey`.

![Cached lookup](<../../_media/cached_lookup_example_a6ac4d.png>)

### Locals

If you're sharing logic across multiple columns or want to compartmentalize your logic, you can create a local variable. A local is a set of logic that doesn't get propagated downstream to the following transformation. Locals can be created within the expression builder by going to **Expression elements** and selecting **Locals**. Create a new one by selecting **Create new**.

![Create local](<../../_media/create_local_68591f.png>)

Locals can reference any expression element including functions, input schema, parameters, and other locals. When referencing other locals, order does matter as the referenced local needs to be "above" the current one.

![Create local 2](<../../_media/create_local_2_27a8a7.png>)

To reference a local in a transformation, either select the local from the **Expression elements** view or reference it with a colon in front of its name. For example, a local called local1 would be referenced by `:local1`. To edit a local definition, hover over it in the expression elements view and select the pencil icon.

![Using locals](<../../_media/using_locals_e02ee2.png>)

## Preview expression results

If [debug mode](<../concepts_data_flow_debug_mode/_index.md>) is switched on, you can interactively use the debug cluster to preview what your expression evaluates to. Select **Refresh** next to data preview to update the results of the data preview. You can see the output of each row given the input columns.

![In-progress preview](<../../_media/preview_expression_0f4f6c.png>)
