---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_tracking_fea/06_Create_a_pipeline_for_the_full_cop"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal - Create a pipeline for the full copy

[← Create datasets](<05_Create_datasets.md>) · [Create a pipeline for the delta copy →](<07_Create_a_pipeline_for_the_delta_co.md>) · section 6/7 of [Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to create a data factory with a pipeline that loads delta data based on change tracking information from Azure SQL Database and moves it to Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the following procedure, you create a pipeline with a copy activity that copies the entire data from the source data store (Azure SQL Database) to the destination data store (Azure Blob Storage):

1. In the Data Factory UI, on the **Author** tab, select **+**, and then select **Pipeline** > **Pipeline**.

   ![Screenshot that shows selections for starting to create a pipeline for a data factory.](<../../_media/new_pipeline_menu_9ee5a8.png>)
1. A new tab appears for configuring the pipeline. The pipeline also appears in the tree view. In the **Properties** window, change the name of the pipeline to **FullCopyPipeline**.
1. In the **Activities** toolbox, expand **Move & transform**. Take one of the following steps:
   - Drag the copy activity to the pipeline designer surface.
   - On the search bar under **Activities**, search for the copy data activity, and then set the name to **FullCopyActivity**.
1. Switch to the **Source** tab. For **Source Dataset**, select **SourceDataset**.
1. Switch to the **Sink** tab. For **Sink Dataset**, select **SinkDataset**.
1. To validate the pipeline definition, select **Validate** on the toolbar. Confirm that there is no validation error. Close the pipeline validation output.
1. To publish entities (linked services, datasets, and pipelines), select **Publish all**. Wait until you see the **Successfully published** message.

    ![Screenshot of the message that says publishing succeeded.](<../../_media/publishing_succeeded_b2e4a4.png>)
1. To see notifications, select the **Show Notifications** button.

### Run the full copy pipeline

1. In the Data Factory UI, on the toolbar for the pipeline, select **Add trigger**, and then select **Trigger now**.

   ![Screenshot that shows the option for triggering a full copy now.](<../../_media/trigger_now_menu_32c5d7.png>)
1. In the **Pipeline run** window, select **OK**.
	
   ![Screenshot that shows a pipeline run confirmation with a parameter check.](<../../_media/trigger_pipeline_run_confirmation_0dae83.png>)

### Monitor the full copy pipeline

1. In the Data Factory UI, select the **Monitor** tab. The pipeline run and its status appear in the list. To refresh the list, select **Refresh**. Hover over the pipeline run to get the **Rerun** or **Consumption** option.
   
   ![Screenshot that shows a pipeline run and status.](<../../_media/monitor_full_copy_pipeline_run_f3873d.png>)
1. To view activity runs associated with the pipeline run, select the pipeline name from the **Pipeline name** column. There's only one activity in the pipeline, so there's only one entry in the list. To switch back to the view of pipeline runs, select the **All pipeline runs** link at the top.

### Review the results

The *incchgtracking* folder of the *adftutorial* container includes a file named `incremental-<GUID>.csv`.

![Screenshot of an output file from a full copy.](<../../_media/full_copy_output_file_4bff8b.png>)

The file should have the data from your database:

```

PersonID,Name,Age
1,"aaaa",21
2,"bbbb",24
3,"cccc",20
4,"dddd",26
5,"eeee",22

5,eeee,PersonID,Name,Age
1,"aaaa",21
2,"bbbb",24
3,"cccc",20
4,"dddd",26
5,"eeee",22

```

## Add more data to the source table

Run the following query against your database to add a row and update a row:

```sql
INSERT INTO data_source_table
(PersonID, Name, Age)
VALUES
(6, 'new','50');

UPDATE data_source_table
SET [Age] = '10', [name]='update' where [PersonID] = 1

```
