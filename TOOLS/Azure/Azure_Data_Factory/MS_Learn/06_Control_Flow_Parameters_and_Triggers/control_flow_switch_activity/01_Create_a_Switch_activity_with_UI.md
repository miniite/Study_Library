---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_switch_activity/01_Create_a_Switch_activity_with_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-switch-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Switch activity in Azure Data Factory - Create a Switch activity with UI

[← overview](<_index.md>) · [JSON syntax →](<02_JSON_syntax.md>) · section 1/4 of [Switch activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - The Switch activity allows you to control the processing flow based on a condition.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-switch-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-switch-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use a Switch activity in a pipeline, complete the following steps:
1. Search for _Switch_ in the pipeline Activities pane, and add a Switch activity to the pipeline canvas.
1. Select the Switch activity on the canvas if it isn't already selected, and its  **Activities** tab, to edit its details.
1. Enter an expression for the Switch to evaluate.  This can be any combination of dynamic [expressions, functions](<../control_flow_expression_language_functions/_index.md>), [system variables](<../control_flow_system_variables.md>), or [outputs from other activities](<../how_to_expression_language_functions/03_Expressions_with_parameters.md#expressions-with-parameters>).
1. Select **Add case** to add more cases.  If no case matches, the Default case activity is used.
1. Enter the value for the new case.
1. Select the Edit button to add activities that are executed when the expression evaluates to the matched case.

![Shows the UI for a Switch activity with numbered indications of each step to configure it.](<../../_media/switch_activity_ui_34a99d.png>)
