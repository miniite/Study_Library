---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers/control_flow_get_metadata_activity/01_Create_a_Get_Metadata_activity_wit"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/06_Control_Flow_Parameters_and_Triggers"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/control-flow-get-metadata-activity"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get Metadata activity in Azure Data Factory or Azure Synapse Analytics - Create a Get Metadata activity with UI

[← overview](<_index.md>) · [Supported capabilities →](<02_Supported_capabilities.md>) · section 1/4 of [Get Metadata activity in Azure Data Factory or Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use the Get Metadata activity in an Azure Data Factory or Azure Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/control-flow-get-metadata-activity](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-get-metadata-activity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use a Get Metadata activity in a pipeline, complete the following steps:

1. Search for _Get Metadata_ in the pipeline Activities pane, and drag a Get Metadata activity to the pipeline canvas.
1. Select the new Get Metadata activity on the canvas if it isn't already selected, and its  **Settings** tab, to edit its details.
1. Choose a dataset, or create a new one with the New button.  Then you can specify filter options and add columns from the available metadata for the dataset.

   ![Shows the UI for a Get Metadata activity.](<../../_media/get_metadata_activity_3e640b.png>)

1. Use the output of the activity as an input to another activity, like a Switch activity in this example.  You can reference the output of the Metadata Activity anywhere dynamic content is supported in the other activity.

   ![Shows the pipeline with a Switch activity added to handle the output of the Get Metadata activity.](<../../_media/using_metadata_in_another_activity_f95f83.png>)

1. In the dynamic content editor, select the Get Metadata activity output to reference it in the other activity.

   ![Shows the dynamic content editor with the output of the Get Metadata activity as the dynamic content.](<../../_media/dynamic_content_editor_using_metadata_38d513.png>)
