---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_filter_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-filter-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Filter activity in Azure Data Factory and Synapse Analytics pipelines

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-filter-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - The Filter activity filters the inputs to Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-filter-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-filter-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use a Filter activity in a pipeline to apply a filter expression to an input array. 
**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Filter activity](https://learn.microsoft.com/en-us/fabric/data-factory/filter-activity).

## Syntax

```json
{
    "name": "MyFilterActivity",
    "type": "filter",
    "typeProperties": {
        "condition": "<condition>",
        "items": "<input array>"
    }
}
```
## Create a Filter activity with UI

To use a Filter activity in a pipeline, complete the following steps:

1. You can use any array type variable or [outputs from other activities](<how_to_expression_language_functions/03_Expressions_with_parameters.md#expressions-with-parameters>) as the input for your filter condition.  To create an array variable, select the background of the pipeline canvas and then select the **Variables** tab to add an array type variable as shown below.

   ![Shows an empty pipeline canvas with an array type variable added to the pipeline.](<../_media/pipeline_array_variable_bf4271.png>)

1. Search for _Filter_ in the pipeline Activities pane, and drag a Filter activity to the pipeline canvas.
1. Select the new Filter activity on the canvas if it is not already selected, and its  **Settings** tab, to edit its details.

   ![Shows the UI for a Filter activity.](<../_media/filter_activity_90f9a2.png>)

1. Select the **Items** field and then select the **Add dynamic content** link to open the dynamic content editor pane.

   ![Shows the &nbsp;Add dynamic content&nbsp; link for the Items property.](<../_media/add_dynamic_content_link_468d7e.png>)

1. Select your input array to be filtered in the dynamic content editor.  In this example, we select the variable created in the first step.

   ![Shows the dynamic content editor with the variable created in the first step selected](<../_media/add_dynamic_content_pane_36d0f8.png>)

1. Use the dynamic content editor again to specify a filter condition for the Condition property, as shown above.
1. You can use the output from the Filter activity as an input to other activities like the [ForEach activity](<control_flow_for_each_activity/_index.md>).

## Type properties

Property | Description | Allowed values | Required
-------- | ----------- | -------------- | --------
name | Name of the `Filter` activity. | String | Yes
type | Must be set to **filter**. | String | Yes
condition | Condition to be used for filtering the input. | Expression | Yes
items | Input array on which filter should be applied. | Expression | Yes

## Example

In this example, the pipeline has two activities: **Filter** and **ForEach**. The Filter activity is configured to filter the input array for items with a value greater than 3. The ForEach activity then iterates over the filtered values and sets the variable **test** to the current value.

```json
{
    "name": "PipelineName",
    "properties": {
        "activities": [{
                "name": "MyFilterActivity",
                "type": "filter",
                "typeProperties": {
                    "condition": "@greater(item(),3)",
                    "items": "@pipeline().parameters.inputs"
                }
            },
            {
            "name": "MyForEach",
            "type": "ForEach",
            "dependsOn": [
                {
                    "activity": "MyFilterActivity",
                    "dependencyConditions": [
                        "Succeeded"
                    ]
                }
            ],
            "userProperties": [],
            "typeProperties": {
                "items": {
                    "value": "@activity('MyFilterActivity').output.value",
                    "type": "Expression"
                },
                "isSequential": "false",
                "batchCount": 1,
                "activities": [
                    {
                        "name": "Set Variable1",
                        "type": "SetVariable",
                        "dependsOn": [],
                        "userProperties": [],
                        "typeProperties": {
                            "variableName": "test",
                            "value": {
                                "value": "@string(item())",
                                "type": "Expression"
                            }
                        }
                    }
                ]
            }
        }],
        "parameters": {
            "inputs": {
                "type": "Array",
                "defaultValue": [1, 2, 3, 4, 5, 6]
            }
        },
        "variables": {
            "test": {
                "type": "String"
            }
        },
        "annotations": []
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
