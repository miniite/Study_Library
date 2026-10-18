---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/parameters_data_flow"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/parameters-data-flow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Parameterizing mapping data flows

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/parameters-data-flow)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to parameterize a mapping data flow from Azure Data Factory and Azure Synapse Analytics pipelines
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/parameters-data-flow](https://learn.microsoft.com/en-us/azure/data-factory/parameters-data-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics 

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Mapping data flows in Azure Data Factory and Synapse pipelines support the use of parameters. Define parameters inside of your data flow definition and use them throughout your expressions. The parameter values are set by the calling pipeline via the Execute Data Flow activity. You have three options for setting the values in the data flow activity expressions:

* Use the pipeline control flow expression language to set a dynamic value
* Use the data flow expression language to set a dynamic value
* Use either expression language to set a static literal value

Use this capability to make your data flows general-purpose, flexible, and reusable. You can parameterize data flow settings and expressions with these parameters.

## Create parameters in a mapping data flow

To add parameters to your data flow, click on the blank portion of the data flow canvas to see the general properties. In the settings pane, you'll see a tab called **Parameter**. Select **New** to generate a new parameter. For each parameter, you must assign a name, select a type, and optionally set a default value.

![Screenshot of create Data Flow parameters.](<../_media/create_params_3efd8a.png>)

## Use parameters in a mapping data flow 

Parameters can be referenced in any data flow expression. Parameters begin with $ and are immutable. you'll find the list of available parameters inside of the Expression Builder under the **Parameters** tab.

![Screenshot shows the available parameters in the Parameters tab.](<../_media/parameter_expression_66e9b3.png>)

You can quickly add additional parameters by selecting **New parameter** and specifying the name and type.

![Screenshot shows the parameters in the Parameters tab with new parameters added.](<../_media/new_parameter_expression_52c484.png>)

## Using parameterized linked services in a mapping data flow

Parameterized linked services can be used in a mapping data flow (for either dataset or inline source types).  

For the inline source type, the linked service parameters are exposed in the data flow activity settings within the pipeline as shown below. 

![Screenshot shows the use of linked service parameters in the data flow.](<../_media/data_flow_params_1_eb894a.png>)

For the dataset source type, the linked service parameters are exposed directly in the dataset configuration. 

## Assign parameter values from a pipeline

Once you've created a data flow with parameters, you can execute it from a pipeline with the Execute Data Flow Activity. After you add the activity to your pipeline canvas, you'll be presented with the available data flow parameters in the activity's **Parameters** tab.

When assigning parameter values, you can use either the [pipeline expression language](<control_flow_expression_language_functions/_index.md>) or the [data flow expression language](<../07_Mapping_Data_Flows_and_Transforms/data_transformation_functions.md>) based on spark types. Each mapping data flow can have any combination of pipeline and data flow expression parameters.

![Screenshot shows the Parameters tab with Data Flow expression selected for the value of myparam.](<../_media/parameter_assign_5888aa.png>)

### Pipeline expression parameters

Pipeline expression parameters allow you to reference system variables, functions, pipeline parameters, and variables similar to other pipeline activities. When you click **Pipeline expression**, a side-nav will open allowing you to enter an expression using the expression builder.

![Screenshot shows the expression builder pane.](<../_media/parameter_pipeline_67944c.png>)

When referenced, pipeline parameters are evaluated and then their value is used in the data flow expression language. The pipeline expression type doesn't need to match the data flow parameter type. 

#### String literals vs expressions

When assigning a pipeline expression parameter of type string, by default quotes will be added and the value will be evaluated as a literal. To read the parameter value as a data flow expression, check the expression box next to the parameter.

![Screenshot shows the Data flow parameters pane Expression selected for a parameter.](<../_media/string_parameter_c5bf60.png>)

If data flow parameter `stringParam` references a pipeline parameter with value `upper(column1)`. 

- If expression is checked, `$stringParam` evaluates to the value of column1 all uppercase.
- If expression isn't checked (default behavior),  `$stringParam` evaluates to `'upper(column1)'`

#### Passing in timestamps

In the pipeline expression language, System variables such as `pipeline().TriggerTime` and functions like `utcNow()` return timestamps as strings in format 'yyyy-MM-dd\'T\'HH:mm:ss.SSSSSSZ'. To convert these into data flow parameters of type timestamp, use string interpolation to include the desired timestamp in a `toTimestamp()` function. For example, to convert the pipeline trigger time into a data flow parameter, you can use `toTimestamp(left('@{pipeline().TriggerTime}', 23), 'yyyy-MM-dd\'T\'HH:mm:ss.SSS')`. 

![Screenshot shows the Parameters tab where you can enter a trigger time.](<../_media/parameter_timestamp_0e0dff.png>)

> **Note**
> Data Flows can only support up to 3 millisecond digits. The `left()` function is used trim off additional digits.

#### Pipeline parameter example

Say you have an integer parameter `intParam` that is referencing a pipeline parameter of type String, `@pipeline.parameters.pipelineParam`. 

![Screenshot shows the Parameters tab with parameters named stringParam and intParam.](<../_media/parameter_pipeline_2_e5463d.png>)

`@pipeline.parameters.pipelineParam` is assigned a value of `abs(1)` at runtime.

![Screenshot shows the Parameters tab with the value of a b s (1) selected.](<../_media/parameter_pipeline_4_420808.png>)

When `$intParam` is referenced in an expression such as a derived column, it will evaluate `abs(1)` return `1`. 

![Screenshot shows the columns value.](<../_media/parameter_pipeline_3_0f1fb4.png>)

### Data flow expression parameters

Select **Data flow expression** will open up the data flow expression builder. You'll be able to reference functions, other parameters and any defined schema column throughout your data flow. This expression will be evaluated as is when referenced.

> **Note**
> If you pass in an invalid expression or reference a schema column that doesn't exist in that transformation, the parameter will evaluate to null.

### Passing in a column name as a parameter

A common pattern is to pass in a column name as a parameter value. If the column is defined in the data flow schema, you can reference it directly as a string expression. If the column isn't defined in the schema, use the `byName()` function. Remember to cast the column to its appropriate type with a casting function such as `toString()`.

For example, if you wanted to map a string column based upon a parameter `columnName`, you can add a derived column transformation equal to `toString(byName($columnName))`.

![Passing in a column name as a parameter](<../_media/parameterize_column_name_7a66ca.png>)

> **Note**
> In data flow expressions, string interpolation (substituting variables inside of the string) isn't supported. Instead, concatenate the expression into string values. For example, `'string part 1' + $variable + 'string part 2'`

## Related content
* [Execute data flow activity](<../07_Mapping_Data_Flows_and_Transforms/control_flow_execute_data_flow_activity/_index.md>)
* [Control flow expressions](<control_flow_expression_language_functions/_index.md>)
