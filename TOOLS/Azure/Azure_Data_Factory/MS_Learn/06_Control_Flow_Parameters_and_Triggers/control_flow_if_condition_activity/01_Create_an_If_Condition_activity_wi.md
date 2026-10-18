---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_if_condition_activity/01_Create_an_If_Condition_activity_wi"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-if-condition-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# If Condition activity in Azure Data Factory and Synapse Analytics pipelines - Create an If Condition activity with UI

[← overview](<_index.md>) · [Example →](<02_Example.md>) · section 1/2 of [If Condition activity in Azure Data Factory and Synapse Analytics pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - The If Condition activity allows you to control the processing flow based on a condition in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-if-condition-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-if-condition-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use an If Condition activity in a pipeline, complete the following steps:

1. Search for _If_ in the pipeline Activities pane, and drag an If Condition activity to the pipeline canvas.
1. Select the new If Condition activity on the canvas if it is not already selected, and its  **Activities** tab, to edit its details.

   ![Shows the UI for an If Condition activity.](<../../_media/if_condition_activity_ab7e58.png>)

1. Enter an expression that returns a boolean true or false value. This can be any combination of dynamic [expressions, functions](<../control_flow_expression_language_functions/_index.md>), [system variables](<../control_flow_system_variables.md>), or [outputs from other activities](<../how_to_expression_language_functions/03_Expressions_with_parameters.md#expressions-with-parameters>).
1. Select the Edit Activities buttons on the Activities tab for the If Condition, or directly from the If Condition on the pipeline canvas, to add activities that will be executed when the expression evaluates to `true` or `false`.

## Syntax

```json

{
    "name": "<Name of the activity>",
    "type": "IfCondition",
    "typeProperties": {
		    "expression": {
            "value": "<expression that evaluates to true or false>",
            "type": "Expression"
		    },

		    "ifTrueActivities": [
            {
                "<Activity 1 definition>"
            },
            {
                "<Activity 2 definition>"
            },
            {
                "<Activity N definition>"
            }
        ],

        "ifFalseActivities": [
            {
                "<Activity 1 definition>"
            },
            {
                "<Activity 2 definition>"
            },
            {
                "<Activity N definition>"
            }
		    ]
    }
}
```

## Type properties

Property | Description | Allowed values | Required
-------- | ----------- | -------------- | --------
name | Name of the if-condition activity. | String | Yes
type | Must be set to **IfCondition** | String | Yes
expression | Expression that must evaluate to true or false | Expression with result type boolean | Yes
ifTrueActivities | Set of activities that are executed when the expression evaluates to `true`. | Array | Yes
ifFalseActivities | Set of activities that are executed when the expression evaluates to `false`. | Array | Yes
