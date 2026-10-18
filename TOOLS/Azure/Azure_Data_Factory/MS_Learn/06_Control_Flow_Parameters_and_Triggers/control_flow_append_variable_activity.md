---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_append_variable_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-append-variable-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Append Variable activity in Azure Data Factory and Synapse Analytics

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-append-variable-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set the Append Variable activity to add a value to an existing array variable defined in a Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-append-variable-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-append-variable-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Append Variable activity](https://learn.microsoft.com/en-us/fabric/data-factory/append-variable-activity).
Use the Append Variable activity to add a value to an existing array variable defined in a Data Factory or Synapse Analytics pipeline.

## Create an Append Variable activity with UI

To use an Append Variable activity in a pipeline, complete the following steps:

1. Select the background of the pipeline canvas and use the Variables tab to add an array type variable:

    ![Shows an empty pipeline canvas with the Variables tab selected having an array type variable named TestVariable.](<../_media/add_pipeline_array_variable_cee1c8.png>)

1. Search for _Append Variable_ in the pipeline Activities pane, and drag an Append Variable activity to the pipeline canvas.
1. Select the Append Variable activity on the canvas if it isn't already selected, and its  **Variables** tab, to edit its details.
1. Select the variable for the Name property.
1. Enter an expression for the value, which is appended to the array in the variable. This can be a literal string expression, or any combination of dynamic [expressions, functions](<control_flow_expression_language_functions/_index.md>), [system variables](<control_flow_system_variables.md>), or [outputs from other activities](<how_to_expression_language_functions/03_Expressions_with_parameters.md#expressions-with-parameters>).

   ![Shows the UI for an Append Variable activity.](<../_media/append_variable_41e9db.png>)

> **Note**
> The appended variable value does not appear in debug output unless you use a [Set Variable activity](<control_flow_set_variable_activity.md>) to explicitly set a new variable with its value.

## Type properties

Property | Description | Required
-------- | ----------- | --------
Name | Name of the activity in pipeline | Yes
Description | Text describing what the activity does | No
Type | Activity Type is AppendVariable | Yes
Value | String literal or expression object value used to append into specified variable | Yes
VariableName | Name of the variable to be modified by activity, the variable must be of type ‘Array’ | Yes

## Related content
Learn about a related control flow activity: 

- [Set Variable Activity](<control_flow_set_variable_activity.md>)
