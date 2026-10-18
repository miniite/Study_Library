---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_set_variable_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-set-variable-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set Variable Activity in Azure Data Factory and Azure Synapse Analytics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-set-variable-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the Set Variable activity to set the value of an existing variable defined in an Azure Data Factory or Azure Synapse Analytics pipeline or to set a pipeline return value.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-set-variable-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-set-variable-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Set Variable activity](https://learn.microsoft.com/en-us/fabric/data-factory/set-variable-activity).

Use the Set Variable activity to set the value of an existing variable of type String, Bool, or Array defined in a Data Factory or Synapse pipeline or use the Set Variable activity to set a pipeline return value (preview).

## Create a Set Variable activity with UI

To use a Set Variable activity in a pipeline, complete the following steps:

1. Select the background of the pipeline canvas and use the Variables tab to add a variable:

![Screenshot of an empty pipeline canvas with the Variables tab selected with an array type variable named TestVariable.](<../_media/add_pipeline_array_variable_cee1c8.png>)

2. Search for _Set Variable_ in the pipeline Activities pane, and drag a Set Variable activity to the pipeline canvas.

3. Select the Set Variable activity on the canvas if it isn't already selected, and then select the **Settings** tab to edit its details.

4. Select **Pipeline variable** for your **Variable type**.

5. Select the variable for the Name property.

6. Enter an expression to set the value for the variables. This expression can be a literal string expression, or any combination of dynamic [expressions, functions](<control_flow_expression_language_functions/_index.md>), [system variables](<control_flow_system_variables.md>), or [outputs from other activities](<how_to_expression_language_functions/03_Expressions_with_parameters.md#expressions-with-parameters>).

![Screenshot of the UI for a Set variable activity.](<../_media/set_variable_activity_15e4bd.png>)
    
## Setting a pipeline return value with UI

We have expanded Set Variable activity to include a special system variable, named _Pipeline Return Value_, allowing communication from the child pipeline to the calling pipeline, in the following scenario. 

You don't need to define the variable, before using it. For more information, see [Pipeline Return Value](<tutorial_pipeline_return_value.md>)

![Screenshot with ExecutePipeline Activity.](<../_media/pipeline_return_value_00_paradigm_09203a.png>)

## Type properties

Property | Description | Required
-------- | ----------- | --------
name | Name of the activity in pipeline | yes
description | Text describing what the activity does | no
type | Must be set to **SetVariable** | yes
variableName | Name of the variable that is set by this activity | yes
value | String literal or expression object value that the variable is assigned to | yes

## Incrementing a variable

A common scenario involving variable is to use a variable as an iterator within an **Until** or **ForEach** activity. In a **Set variable** activity, you can't reference the variable being set in the `value` field, that is, no self-referencing. To work around this limitation, set a temporary variable and then create a second **Set variable** activity. The second **Set variable** activity sets the value of the iterator to the temporary variable. Here's an example of this pattern:

* First you define two variables: one for the iterator, and one for temporary storage.

![Screenshot shows defining variables.](<../_media/set_variable_integer_9e12f9.png>)

* Then you use two activities to increment values

![Screenshot shows increment variable.](<../_media/increment_variable_56a7d0.png>)

``` json
{
    "name": "pipeline1",
    "properties": {
        "activities": [
            {
                "name": "Increment J",
                "type": "SetVariable",
                "dependsOn": [],
                "policy": {
                    "secureOutput": false,
                    "secureInput": false
                },
                "userProperties": [],
                "typeProperties": {
                    "variableName": "temp_j",
                    "value": {
                        "value": "@add(variables('counter_i'),1)",
                        "type": "Expression"
                    }
                }
            },
            {
                "name": "Set I",
                "type": "SetVariable",
                "dependsOn": [
                    {
                        "activity": "Increment J",
                        "dependencyConditions": [
                            "Succeeded"
                        ]
                    }
                ],
                "policy": {
                    "secureOutput": false,
                    "secureInput": false
                },
                "userProperties": [],
                "typeProperties": {
                    "variableName": "counter_i",
                    "value": {
                        "value": "@variables('temp_j')",
                        "type": "Expression"
                    }
                }
            }
        ],
        "variables": {
            "counter_i": {
                "type": "Integer",
                "defaultValue": 0
            },
            "temp_j": {
                "type": "Integer",
                "defaultValue": 0
            }
        },
        "annotations": []
    }
}
```

Variables are scoped at the pipeline level. This means that they're not thread safe and can cause unexpected and undesired behavior if they're accessed from within a parallel iteration activity such as a ForEach loop, especially when the value is also being modified within that foreach activity.

## Related content
Learn about another related control flow activity: 
- [Append Variable Activity](<control_flow_append_variable_activity.md>)
