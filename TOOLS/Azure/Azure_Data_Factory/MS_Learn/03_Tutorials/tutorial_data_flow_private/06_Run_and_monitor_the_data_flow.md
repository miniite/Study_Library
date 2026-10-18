---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow_private/06_Run_and_monitor_the_data_flow"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data securely by using mapping data flow - Run and monitor the data flow

[← Build transformation logic in the data flow canvas](<05_Build_transformation_logic_in_the.md>) · [overview ↑](<_index.md>) · section 6/6 of [Transform data securely by using mapping data flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can debug a pipeline before you publish it. In this step, you trigger a debug run of the data flow pipeline. While the data preview doesn't write data, a debug run will write data to your sink destination.

1. Go to the pipeline canvas. Select **Debug** to trigger a debug run.

1. Pipeline debugging of data flow activities uses the active debug cluster but still takes at least a minute to initialize. You can track the progress via the **Output** tab. After the run is successful, select the eyeglasses icon for run details.

1. On the details page, you can see the number of rows and the time spent on each transformation step.

    ![Screenshot that shows a monitoring run.](<../../_media/run_details_2008dd.png>)
1. Select a transformation to get detailed information about the columns and partitioning of the data.

If you followed this tutorial correctly, you should have written 83 rows and 2 columns into your sink folder. You can verify the data is correct by checking your blob storage.

## Summary

In this tutorial, you used the Data Factory UI to create a pipeline that copies and transforms data from a Data Lake Storage Gen2 source to a Data Lake Storage Gen2 sink (both allowing access to only selected networks) by using mapping data flow in [Data Factory Managed Virtual Network](<../../12_Security/managed_virtual_network_private_endpoint/_index.md>).
