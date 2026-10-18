---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_web_activity/01_Create_a_Web_activity_with_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-web-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Web activity in Azure Data Factory and Azure Synapse Analytics - Create a Web activity with UI

[← overview](<_index.md>) · [Syntax →](<02_Syntax.md>) · section 1/5 of [Web activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how you can use Web Activity, one of the control flow activities supported by Azure Data Factory and Azure Synapse Analytics, to invoke a REST endpoint from a pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-web-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-web-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use a Web activity in a pipeline, complete the following steps:

1. Search for _Web_ in the pipeline Activities pane, and drag a Web activity to the pipeline canvas.
1. Select the new Web activity on the canvas if it isn't already selected, and its  **Settings** tab, to edit its details.

   ![Shows the UI for a Web activity.](<../../_media/web_activity_f76591.png>)

1. Specify a URL, which can be a literal URL string, or any combination of dynamic [expressions, functions](<../control_flow_expression_language_functions/_index.md>), [system variables](<../control_flow_system_variables.md>), or [outputs from other activities](<../how_to_expression_language_functions/03_Expressions_with_parameters.md#expressions-with-parameters>). Provide other details to be submitted with the request.
1. Use the output from the activity as the input to any other activity, and reference the output anywhere dynamic content is supported in the destination activity.
