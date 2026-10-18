---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_copy_data_portal/04_Trigger_the_pipeline_manually"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Copy data from Azure Blob storage to a database in Azure SQL Database by using Azure Data Factory - Trigger the pipeline manually

[← Create a pipeline](<03_Create_a_pipeline.md>) · [Trigger the pipeline on a schedule →](<05_Trigger_the_pipeline_on_a_schedule.md>) · section 4/6 of [Tutorial: Copy data from Azure Blob storage to a database in Azure SQL Database by using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - This tutorial provides instructions to create a data factory with a pipeline with a copy activity to copy data from Azure Blob storage to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you manually trigger the pipeline you published in the previous step.

1. Select **Add trigger** on the toolbar, and then select **Trigger Now**.

1. On the **Pipeline Run** page, select **OK**.  

1. Go to the **Monitor** tab on the left. You see a pipeline run that is triggered by a manual trigger. You can use links under the **PIPELINE NAME** column to view activity details and to rerun the pipeline.

    ![Monitor pipeline runs](<../../_media/monitor_pipeline_inline_and_expended_905797.png>)

1. To see activity runs associated with the pipeline run, select the **CopyPipeline** link under the **PIPELINE NAME** column. In this example, there's only one activity, so you see only one entry in the list. For details about the copy operation, hover over the activity and
1. select the **Details** link (eyeglasses icon) under the **ACTIVITY NAME** column. Select **All pipeline runs** at the top to go back to the Pipeline Runs view. To refresh the view, select **Refresh**.

    ![Monitor activity runs](<../../_media/view_activity_runs_inline_and_expended_1cba64.png>)

1. Verify that two more rows are added to the **emp** table in the database.
