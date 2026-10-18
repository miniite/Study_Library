---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow/03_Create_a_pipeline_with_a_Data_Flow"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Transform data using mapping data flows - Create a pipeline with a Data Flow activity

[← Create a data factory](<02_Create_a_data_factory.md>) · [Build transformation logic in the data flow canvas →](<04_Build_transformation_logic_in_the.md>) · section 3/5 of [Tutorial: Transform data using mapping data flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flow
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a pipeline that contains a Data Flow activity.

1. On the home page of Azure Data Factory, select **Orchestrate**.

   ![Screenshot that shows the Azure Data Factory home page.](<../../_media/orchestrate_93a646.png>)

1. Now a window is open for a new pipeline. In the **General** tab for the pipeline properties, enter **TransformMovies** for **Name** of the pipeline.
1. In the **Activities** pane, expand the **Move and Transform** accordion. Drag and drop the **Data Flow** activity from the pane to the pipeline canvas.

    ![Screenshot that shows the pipeline canvas where you can drop the Data Flow activity.](<../../_media/activity_717cbd.png>)

1. Name your data flow activity **DataFlow1**.

1. In the top bar of the pipeline canvas, slide the **Data Flow debug** slider on. Debug mode allows for interactive testing of transformation logic against a live Spark cluster. Data Flow clusters take 5-7 minutes to warm up and users are recommended to turn on debug first if they plan to do Data Flow development. For more information, see [Debug Mode](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_debug_mode/_index.md>).

    ![Screenshot that shows the switch to turn on the dataflow debug.](<../../_media/dataflow_debug_a5ec1d.png>)
