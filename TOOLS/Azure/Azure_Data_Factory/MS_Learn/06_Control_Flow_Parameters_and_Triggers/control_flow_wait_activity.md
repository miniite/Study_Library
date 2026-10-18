---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_wait_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-wait-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Execute Wait activity in Azure Data Factory and Synapse Analytics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-wait-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - The Wait activity in Azure Data Factory and Synapse Analytics pauses the execution of a pipeline for a specified period.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-wait-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-wait-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use a Wait activity in a pipeline, the pipeline waits for the specified period of time before continuing with execution of subsequent activities. 

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Wait activity](https://learn.microsoft.com/en-us/fabric/data-factory/wait-activity).

## Create a Wait activity with UI

To use a Wait activity in a pipeline, complete the following steps:

1. Search for _Wait_ in the pipeline Activities pane, and drag a Wait activity to the pipeline canvas.
1. Select the new Wait activity on the canvas if it is not already selected, and its  **Settings** tab, to edit its details.

   ![Shows the UI for a Wait activity.](<../_media/wait_activity_4d2a1f.png>)

1. Enter a number of seconds for the activity to wait. This can be a literal number, or any combination of dynamic [expressions, functions](<control_flow_expression_language_functions/_index.md>), [system variables](<control_flow_system_variables.md>), or [outputs from other activities](<how_to_expression_language_functions/03_Expressions_with_parameters.md#expressions-with-parameters>).

## Syntax

```json
{
    "name": "MyWaitActivity",
    "type": "Wait",
    "typeProperties": {
        "waitTimeInSeconds": 1
    }
}

```

## Type properties

Property | Description | Allowed values | Required
-------- | ----------- | -------------- | --------
name | Name of the `Wait` activity. | String | Yes
type | Must be set to **Wait**. | String | Yes
waitTimeInSeconds | The number of seconds that the pipeline waits before continuing with the processing. | Integer | Yes

## Example

> **Note**
> This section provides JSON definitions and sample PowerShell commands to run the pipeline. For a walkthrough with step-by-step instructions to create a pipeline by using Azure PowerShell and JSON definitions, see [tutorial: create a data factory by using Azure PowerShell](<../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_powershell/_index.md>).

### Pipeline with Wait activity
In this example, the pipeline has two activities: **Until** and **Wait**. The Wait activity is configured to wait for one second. The pipeline runs the Web activity in a loop with one second waiting time between each run. 

```json
{
    "name": "DoUntilPipeline",
    "properties": {
        "activities": [
            {
                "type": "Until",
                "typeProperties": {
                    "expression": {
                        "value": "@equals('Failed', coalesce(body('MyUnauthenticatedActivity')?.status, actions('MyUnauthenticatedActivity')?.status, 'null'))",
                        "type": "Expression"
                    },
                    "timeout": "00:10:00",
                    "activities": [
                        {
                            "name": "MyUnauthenticatedActivity",
                            "type": "WebActivity",
                            "typeProperties": {
                                "method": "get",
                                "url": "https://www.fake.com/",
                                "headers": {
                                    "Content-Type": "application/json"
                                }
                            },
                            "dependsOn": [
                                {
                                    "activity": "MyWaitActivity",
                                    "dependencyConditions": [ "Succeeded" ]
                                }
                            ]
                        },
                        {
                            "type": "Wait",
                            "typeProperties": {
                                "waitTimeInSeconds": 1
                            },
                            "name": "MyWaitActivity"
                        }
                    ]
                },
                "name": "MyUntilActivity"
            }
        ]
    }
}

```

## Related content
See other supported control flow activities: 

- [If Condition Activity](<control_flow_if_condition_activity/_index.md>)
- [Execute Pipeline Activity](<control_flow_execute_pipeline_activity.md>)
- [For Each Activity](<control_flow_for_each_activity/_index.md>)
- [Get Metadata Activity](<control_flow_get_metadata_activity/_index.md>)
- [Lookup Activity](<control_flow_lookup_activity/_index.md>)
- [Web Activity](<control_flow_web_activity/_index.md>)
- [Until Activity](<control_flow_until_activity/_index.md>)
