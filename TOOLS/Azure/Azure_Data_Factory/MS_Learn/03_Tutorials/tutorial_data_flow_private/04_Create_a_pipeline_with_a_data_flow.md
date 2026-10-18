---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow_private/04_Create_a_pipeline_with_a_data_flow"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data securely by using mapping data flow - Create a pipeline with a data flow activity

[← Create an Azure IR in Data Factory Managed Virtual Network](<03_Create_an_Azure_IR_in_Data_Factory.md>) · [Build transformation logic in the data flow canvas →](<05_Build_transformation_logic_in_the.md>) · section 4/6 of [Transform data securely by using mapping data flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you'll create a pipeline that contains a data flow activity.

1. On the home page of Azure Data Factory, select **Orchestrate**.

   ![Screenshot that shows the data factory home page with the Orchestrate button highlighted.](<../../_media/orchestrate_93a646.png>)

1. In the properties pane for the pipeline, enter **TransformMovies** for the pipeline name.
1. In the **Activities** pane, expand **Move and Transform**. Drag the **Data Flow** activity from the pane to the pipeline canvas.

1. In the **Adding data flow** pop-up, select **Create new data flow** and then select **Mapping Data Flow**. Select **OK** when you're finished.

    ![Screenshot that shows Mapping Data Flow.](<../../_media/mapping_dataflow_a3d391.png>)

1. Name your data flow **TransformMovies** in the properties pane.
1. In the top bar of the pipeline canvas, slide the **Data Flow debug** slider on. Debug mode allows for interactive testing of transformation logic against a live Spark cluster. Data Flow clusters take 5-7 minutes to warm up and users are recommended to turn on debug first if they plan to do Data Flow development. For more information, see [Debug Mode](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_debug_mode/_index.md>).

    ![Screenshot that shows the Data flow debug slider.](<../../_media/dataflow_debug_70a519.png>)
