---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_for_each_activity/01_Create_a_ForEach_activity_with_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-for-each-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ForEach activity in Azure Data Factory and Azure Synapse Analytics - Create a ForEach activity with UI

[← overview](<_index.md>) · [Syntax →](<02_Syntax.md>) · section 1/6 of [ForEach activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - The For Each Activity defines a repeating control flow in an Azure Data Factory or Azure Synapse Analytics pipeline. The For Each Activity is used for iterating over a collection to execute actions on each item in the collection individually.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-for-each-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-for-each-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use a ForEach activity in a pipeline, complete the following steps:

1. You can use any array type variable or [outputs from other activities](<../how_to_expression_language_functions/03_Expressions_with_parameters.md#expressions-with-parameters>) as the input for your ForEach activity.  To create an array variable, select the background of the pipeline canvas and then select the **Variables** tab to add an array type variable as shown below.

   ![Shows an empty pipeline canvas with an array type variable added to the pipeline.](<../../_media/pipeline_array_variable_bf4271.png>)

1. Search for _ForEach_ in the pipeline Activities pane, and drag a ForEach activity to the pipeline canvas.
1. Select the new ForEach activity on the canvas if it is not already selected, and its  **Settings** tab, to edit its details.

   ![Shows the UI for a Filter activity.](<../../_media/for_each_activity_5c2f06.png>)

1. Select the **Items** field and then select the **Add dynamic content** link to open the dynamic content editor pane.

   ![Shows the &nbsp;Add dynamic content&nbsp; link for the Items property.](<../../_media/add_dynamic_content_link_5c4cb5.png>)

1. Select your input array to be filtered in the dynamic content editor.  In this example, we select the variable created in the first step.

   ![Shows the dynamic content editor with the variable created in the first step selected](<../../_media/add_dynamic_content_pane_36d0f8.png>)

1. Select the Activities editor on the ForEach activity to add one or more activities to be executed for each item in the input **Items** array.

   ![Shows the Activities editor button on the ForEach activity in the pipeline editor window.](<../../_media/activity_editor_button_2cbf3b.png>)

1. In any activities you create within the ForEach activity, you can reference the current item the ForEach activity is iterating through from the **Items** list.  You can reference the current item anywhere you can use a dynamic expression to specify a property value.  In the dynamic content editor, select the ForEach iterator to return the current item.

   ![Shows the dynamic content editor with the ForEach iterator selected.](<../../_media/add_dynamic_content_for_each_iterator_31f42a.png>)
