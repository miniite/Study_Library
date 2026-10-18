---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/transform_data_using_databricks_notebook/04_Monitor_the_pipeline_run"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a Databricks notebook with the Databricks Notebook Activity in Azure Data Factory - Monitor the pipeline run

[← Create a pipeline](<03_Create_a_pipeline.md>) · [overview ↑](<_index.md>) · section 4/4 of [Run a Databricks notebook with the Databricks Notebook Activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how you can use the Databricks Notebook Activity in an Azure data factory to run a Databricks notebook against the databricks jobs cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1.  Switch to the **Monitor** tab. Confirm that you see a pipeline run. It takes approximately 5-8 minutes to create a Databricks job cluster, where the notebook is executed.

    ![Screenshot showing how to monitor the pipeline.](<../../_media/databricks_notebook_activity_image_22_f2f045.png>) 

1.  Select **Refresh** periodically to check the status of the pipeline run.

1.  To see activity runs associated with the pipeline run, select **pipeline1** link in the **Pipeline name** column.

1. In the **Activity runs** page, select **Output** in the **Activity name** column to view the output of each activity, and you can find the link to Databricks logs in the **Output** pane for more detailed Spark logs.

1. You can switch back to the pipeline runs view by selecting the **All pipeline runs** link in the breadcrumb menu at the top.

## Verify the output

You can log on to the **Azure Databricks workspace**, go to **Job Runs** and you can see the **Job** status as *pending execution, running, or terminated*.

You can select the **Job name** and navigate to see further details. On successful run, you can validate the parameters passed and the output of the Python notebook.

## Summary

The pipeline in this sample triggers a Databricks Notebook activity and passes a parameter to it. You learned how to:

  - Create a data factory.

  - Create a pipeline that uses a Databricks Notebook activity.

  - Trigger a pipeline run.

  - Monitor the pipeline run.
