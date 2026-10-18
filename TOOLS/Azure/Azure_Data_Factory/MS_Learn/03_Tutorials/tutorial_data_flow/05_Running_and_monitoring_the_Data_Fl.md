---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow/05_Running_and_monitoring_the_Data_Fl"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Transform data using mapping data flows - Running and monitoring the Data Flow

[← Build transformation logic in the data flow canvas](<04_Build_transformation_logic_in_the.md>) · [overview ↑](<_index.md>) · section 5/5 of [Tutorial: Transform data using mapping data flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flow
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can debug a pipeline before you publish it. In this step, you're going to trigger a debug run of the data flow pipeline. While data preview doesn't write data, a debug run writes data to your sink destination.

1. Go to the pipeline canvas. Select **Debug** to trigger a debug run.

    ![Screenshot that shows the pipeline canvas with Debug highlighted.](<../../_media/select_debug_72846e.png>)

1. Pipeline debug of Data Flow activities uses the active debug cluster but still take at least a minute to initialize. You can track the progress via the **Output** tab. Once the run is successful, hover over the run and select the eyeglasses icon to open the monitoring pane.

    ![Screenshot of the completed pipeline status, with the output actions highlighted.](<../../_media/select_glasses_dd5bde.png>)

1. In the monitoring pane, select the **Stages** button to see the number of rows and time spent in each transformation step.

    ![Screenshot that shows the monitoring pane with the Stages button highlighted.](<../../_media/select_stages_ab4a97.png>)

    ![Screenshot of the monitoring pane where you can see the number of rows and time spent in each transformation step.](<../../_media/data_flow_stages_60136c.png>)

1. Select a transformation to get detailed information about the columns and partitioning of the data.

    ![Screenshot of the monitoring transformation pane.](<../../_media/review_stage_c274b1.png>)

If you followed this tutorial correctly, you should have written 83 rows and 2 columns into your sink folder. You can verify the data is correct by checking your blob storage.

## Related content

The pipeline in this tutorial runs a data flow that aggregates the average rating of comedies from 1910 to 2000 and writes the data to ADLS. You learned how to:

> [!div class="checklist"]
> * Create a data factory.
> * Create a pipeline with a Data Flow activity.
> * Build a mapping data flow with four transformations.
> * Test run the pipeline.
> * Monitor a Data Flow activity

Learn more about the [data flow expression language](<../../07_Mapping_Data_Flows_and_Transforms/data_transformation_functions.md>).
