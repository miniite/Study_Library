---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_fail_activity"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-fail-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Execute a Fail activity in Azure Data Factory and Synapse Analytics

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-fail-activity)

<!-- explainer:start -->
> **From Microsoft Learn** - This article discusses how a Fail activity in Azure Data Factory and Synapse Analytics intentionally throws an error in a pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-fail-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-fail-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You might occasionally want to throw an error in a pipeline intentionally. A [Lookup activity](<control_flow_lookup_activity/_index.md>) might return no matching data, or a [Custom activity](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-dotnet-custom-activity) might finish with an internal error. Whatever the reason might be, now you can use a Fail activity in a pipeline and customize both its error message and error code.

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> For the equivalent activity in Data Factory in Microsoft Fabric, see [Fail activity](https://learn.microsoft.com/en-us/fabric/data-factory/fail-activity).

## Create a Fail activity with UI

To use a Fail activity in a pipeline, complete the following steps:

1. Search for _Fail_ in the pipeline Activities pane, and drag a Fail activity to the pipeline canvas.
1. Select the new Fail activity on the canvas if it isn't already selected, and its  **Settings** tab, to edit its details.

   ![Shows the UI for a Fail activity.](<../_media/fail_activity_0c3ab9.png>)

1. Enter a failure message and error code. These values can be literal string expressions, or any combination of dynamic [expressions, functions](<control_flow_expression_language_functions/_index.md>), [system variables](<control_flow_system_variables.md>), or [outputs from other activities](<how_to_expression_language_functions/03_Expressions_with_parameters.md#expressions-with-parameters>).

## Syntax

```json
{
    "name": "MyFailActivity",
    "type": "Fail",
    "typeProperties": {
        "errorCode": "500",
        "message": "My Custom Error Message"
    }
}

```

## Type properties

| Property | Description | Allowed values | Required |
| --- | --- | --- | --- |
| name | The name of the Fail activity. | String | Yes |
| type | Must be set to **Fail**. | String | Yes |
| message | The error message that surfaced in the Fail activity. It can be dynamic content to be evaluated at runtime. | String | Yes |
| errorCode | The error code that categorizes the error type of the Fail activity. It can be dynamic content to be evaluated at runtime. | String | Yes |
| | |

## Understand the Fail activity error code

Pipeline authors ordinarily set the error message and error code of the Fail activity. To understand the specific meanings of the error codes, contact the pipeline developer. However, in the following edge cases, Azure Data Factory sets the error message and/or error code.

| Situation description | Error message | Error code |
| --- | --- | --- |
The (dynamic) content in `message` and `errorCode` is interpreted correctly. | The error message set by the user | The error code set by the user |
The dynamic content in both `message` and `errorCode` can't be interpreted. | "Failed to interpret _<activity_name>_ fail message or error code" | `ErrorCodeNotString` |
| The dynamic content in `message` can't be interpreted as a string. | "_<activity_name>_ fail message parameter couldn't be interpreted as a string" | The error code  set by the user |
| The dynamic content in `message` resolves to null, an empty string, or white spaces. | "Failed to interpret _<activity_name>_ fail message or error code" | The error code set by the user |
| The dynamic content in `errorCode` can't be interpreted as a string. | The error message set by the user | `ErrorCodeNotString` |
| The dynamic content in `errorCode` resolves to null, an empty string, or white spaces. | The error message set by the user | `ErrorCodeNotString` |
| The value for `message` or `errorCode` that's provided by the user isn't string-able.* | Pipeline _fails_ with: "Invalid value for property <`errorCode`/`message`>" | |
| The `message` field is missing.* | "Fail message wasn't provided" | The error code set by the user |
| The `errorCode` field is missing.* | The error message set by the user | `ErrorCodeNotString` |
| | |

\* This situation shouldn't occur if the pipeline is developed with the web user interface (UI) of Data Factory.

## Related content

See other supported control flow activities, including:

- [If Condition activity](<control_flow_if_condition_activity/_index.md>)
- [Execute Pipeline activity](<control_flow_execute_pipeline_activity.md>)
- [For Each activity](<control_flow_for_each_activity/_index.md>)
- [Get Metadata activity](<control_flow_get_metadata_activity/_index.md>)
- [Lookup activity](<control_flow_lookup_activity/_index.md>)
- [Web activity](<control_flow_web_activity/_index.md>)
- [Until activity](<control_flow_until_activity/_index.md>)
- [Understand pipeline error](<../11_Monitoring_Troubleshooting_and_Cost/tutorial_pipeline_failure_error_handling/_index.md>)
