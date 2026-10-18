---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_until_activity/01_Create_an_Until_activity_with_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-until-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Until activity in Azure Data Factory and Synapse Analytics - Create an Until activity with UI

[← overview](<_index.md>) · [Example 1 →](<02_Example_1.md>) · section 1/3 of [Until activity in Azure Data Factory and Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - The Until activity in Azure Data Factory and Synapse Analytics pipelines executes a set of activities in a loop until the condition associated with the activity evaluates to true or it times out.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-until-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-until-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use an Until activity in a pipeline, complete the following steps:

1. Search for _Until_ in the pipeline Activities pane, and drag a Until activity to the pipeline canvas. 
1. Select the Until activity on the canvas if it isn't already selected, and its  **Settings** tab, to edit its details.

   ![Shows the Settings tab of the Until activity in the pipeline canvas.](<../../_media/until_activity_fd7b12.png>)

1. Enter an expression that will be evaluated after all child activities defined in the Until activity is executed. If the expression evaluates to false, the Until activity executes all its child activities again. When it evaluates to true, the Until activity completes. The expression can be a literal string expression, or any combination of dynamic [expressions, functions](<../control_flow_expression_language_functions/_index.md>), [system variables](<../control_flow_system_variables.md>), or [outputs from other activities](<../how_to_expression_language_functions/03_Expressions_with_parameters.md#expressions-with-parameters>). The example below checks the value of a previously defined pipeline array variable called TestVariable to see if it evaluates to ['done'].

   ![Shows the &nbsp;Add dynamic content&nbsp; pane with an expression to check a variable for a defined value.](<../../_media/dynamic_content_to_check_variable_value_48e091.png>)

2. Define activities that the Until activity executes by selecting the Edit Activities button on the Until activity directly, or by selecting the Activities tab to select it there. A new activities editor pane is displayed where you can add any activities for the Until activity to execute. In this example, a Set Variable activity sets the value of the referenced variable to 'done'. So the Until activity's expression will be true the first time it's executed, and then the Until activity will stop. 
You can use similar variables to check any conditions. The Until activity executes its child activities each time the expression is evaluated, until the conditions are met. If you iterate over multiple activities, there's potential delay in exiting the loop because of aggregation and cleanup work performed by the pipeline. 

   ![Shows the activities editor for an Until activity with a Set Variable activity defined.](<../../_media/child_activities_editor_2717cd.png>)

## Syntax

```json
{
    "type": "Until",
    "typeProperties": {
        "expression":  {
            "value":  "<expression that evaluates to true or false>", 
            "type": "Expression"
        },
        "timeout": "<time out for the loop. for example: 00:10:00 (10 minute)>",
        "activities": [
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
    },
    "name": "MyUntilActivity"
}

```

## Type properties

Property | Description | Allowed values | Required
-------- | ----------- | -------------- | --------
name | Name of the `Until` activity. | String | Yes
type | Must be set to **Until**. | String | Yes
expression | Expression that must evaluate to true or false | Expression. | Yes
timeout | The do-until loop times out after the specified time here. | String. `d.hh:mm:ss` (or) `hh:mm:ss`. The default value is seven days. Maximum value is: 90 days. | No
Activities | Set of activities that are executed until expression evaluates to `true`. | Array of activities. |  Yes
