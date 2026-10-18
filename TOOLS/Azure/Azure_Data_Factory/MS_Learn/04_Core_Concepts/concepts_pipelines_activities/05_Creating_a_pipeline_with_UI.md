---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_pipelines_activities/05_Creating_a_pipeline_with_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipelines and activities in Azure Data Factory and Azure Synapse Analytics - Creating a pipeline with UI

[← Control flow activities](<04_Control_flow_activities.md>) · [Pipeline JSON →](<06_Pipeline_JSON.md>) · section 5/10 of [Pipelines and activities in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Learn how to use pipelines and activities in Azure Data Factory and Azure Synapse Analytics to create data-driven workflows for data movement and processing scenarios.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Azure Data Factory**
To create a new pipeline, navigate to the Author tab in Data Factory Studio (represented by the pencil icon), then select the plus sign and choose Pipeline from the menu, and Pipeline again from the submenu.

![Shows the steps to create a new pipeline using Azure Data Factory Studio.](<../../_media/create_pipeline_with_ui_5a685b.png>)

Data factory displays the pipeline editor where you can find:

1. All activities that can be used within the pipeline.
1. The pipeline editor canvas, where activities appear when added to the pipeline.
1. The pipeline configurations pane, including parameters, variables, general settings, and output.
1. The pipeline properties pane, where the pipeline name, optional description, and annotations can be configured. This pane also shows any related items to the pipeline within the data factory.

![Screenshot that shows the pipeline editor pane in Azure Data Factory studio with each of the sections described highlighted.](<../../_media/pipeline_configuration_with_ui_abeaf1.png>)

**Synapse Analytics**
To create a new pipeline, navigate to the Integrate tab in Synapse Studio (represented by the pipeline icon), then select the plus sign and choose Pipeline from the menu.

![Shows the steps to create a new pipeline using Synapse Studio.](<../../_media/create_pipeline_with_ui_synapse_ddc47d.png>)

Synapse displays the pipeline editor where you can find:

1. All activities that can be used within the pipeline.
1. The pipeline editor canvas, where activities appear when added to the pipeline.
1. The pipeline configurations pane, including parameters, variables, general settings, and output.
1. The pipeline properties pane, where the pipeline name, optional description, and annotations can be configured. This pane also shows any related items to the pipeline in the Synapse workspace.

![Shows the pipeline editor pane in Synapse studio with each of the sections described above highlighted.](<../../_media/pipeline_configuration_with_ui_synapse_88b19e.png>)

---
