---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_data_capture/07_Create_a_pipeline_to_copy_the_chan"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from Azure SQL Managed Instance to Azure Storage using change data capture (CDC) - Create a pipeline to copy the changed data - Monitor the incremental copy pipeline

[← Create a pipeline to copy the changed data - Configure the tumbling window trigger and CDC window parameters](<06_Create_a_pipeline_to_copy_the_chan.md>) · [Create a pipeline to copy the changed data - Review the results →](<08_Create_a_pipeline_to_copy_the_chan.md>) · section 7/9 of [Incrementally load data from Azure SQL Managed Instance to Azure Storage using change data capture (CDC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - In this tutorial, you create an Azure Data Factory pipeline that copies delta data incrementally from a table in Azure SQL Managed Instance database to Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Click the **Monitor** tab on the left. You see the pipeline run in the list and its status. To refresh the list, click **Refresh**. Hover near the name of the pipeline to access the Rerun action and Consumption report.

    ![Pipeline runs](<../../_media/copy_pipeline_runs_6a2729.png>)
2. To view activity runs associated with the pipeline run, click the Pipeline name. If changed data was detected, there will be three activities including the copy activity otherwise there will only be two entries in the list. To switch back to the pipeline runs view, click the **All Pipelines** link at the top.

    ![Activity runs](<../../_media/copy_activity_runs_416ed1.png>)
