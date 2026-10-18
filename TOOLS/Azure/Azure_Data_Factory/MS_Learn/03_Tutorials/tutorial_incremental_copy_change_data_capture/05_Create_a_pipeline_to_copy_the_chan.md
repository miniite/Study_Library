---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_data_capture/05_Create_a_pipeline_to_copy_the_chan"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from Azure SQL Managed Instance to Azure Storage using change data capture (CDC) - Create a pipeline to copy the changed data

[← Create datasets](<04_Create_datasets.md>) · [Create a pipeline to copy the changed data - Configure the tumbling window trigger and CDC window parameters →](<06_Create_a_pipeline_to_copy_the_chan.md>) · section 5/9 of [Incrementally load data from Azure SQL Managed Instance to Azure Storage using change data capture (CDC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - In this tutorial, you create an Azure Data Factory pipeline that copies delta data incrementally from a table in Azure SQL Managed Instance database to Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a pipeline, which first checks the number of changed records present in the change table using a **lookup activity**. An IF condition activity checks whether the number of changed records is greater than zero and runs a **copy activity** to copy the inserted/updated/deleted data from Azure SQL Database to Azure Blob Storage. Lastly, a tumbling window trigger is configured and the start and end times will be passed to the activities as the start and end window parameters. 

1. In the Data Factory UI, switch to the **Edit** tab. Click **+ (plus)** in the left pane, and click **Pipeline**.

    ![New pipeline menu](<../../_media/new_pipeline_menu_d3e29e.png>)
2. You see a new tab for configuring the pipeline. You also see the pipeline in the treeview. In the **Properties** window, change the name of the pipeline to **IncrementalCopyPipeline**.

    ![Pipeline name](<../../_media/incremental_copy_pipeline_name_08f220.png>)
3. Expand **General** in the **Activities** toolbox, and drag-drop the **Lookup** activity to the pipeline designer surface. Set the name of the activity to **GetChangeCount**. This activity gets the number of records in the change table for a given time window.

    ![Lookup Activity - name](<../../_media/first_lookup_activity_name_148581.png>)
4. Switch to the **Settings** in the **Properties** window:

   1. Specify the SQL MI dataset name for the **Source Dataset** field.

   2. Select the Query option and enter the following into the query box:
    ```sql
    DECLARE  @from_lsn binary(10), @to_lsn binary(10);  
    SET @from_lsn =sys.fn_cdc_get_min_lsn('dbo_customers');  
    SET @to_lsn = sys.fn_cdc_map_time_to_lsn('largest less than or equal',  GETDATE());
    SELECT count(1) changecount FROM cdc.fn_cdc_get_net_changes_dbo_customers(@from_lsn, @to_lsn, 'all')
    ```

   3. Enable **First row only**

    ![Lookup Activity - settings](<../../_media/first_lookup_activity_settings_d3278b.png>)

5. Click the **Preview data** button to ensure a valid output is obtained by the lookup activity

    ![Lookup Activity - preview](<../../_media/first_lookup_activity_preview_e8b18b.png>)
6. Expand **Iteration & conditionals** in the **Activities** toolbox, and drag-drop the **If Condition** activity to the pipeline designer surface. Set the name of the activity to **HasChangedRows**. 

    ![If Condition Activity - name](<../../_media/if_condition_activity_name_c0926a.png>)
7. Switch to the **Activities** in the **Properties** window:

   1. Enter the following **Expression**
   
    ```adf
    @greater(int(activity('GetChangeCount').output.firstRow.changecount),0)
    ```

   2. Click on the pencil icon to edit the True condition.

   ![If Condition Activity - settings](<../../_media/if_condition_activity_setting_4a2f23.png>)

   3. Expand **General** in the **Activities** toolbox and drag-drop a **Wait** activity to the pipeline designer surface. This is a temporary activity in order to debug the If condition and will be changed later in the tutorial. 

   ![If Condition True - wait](<../../_media/if_condition_activity_wait_cc1143.png>)

   4. Click on the IncrementalCopyPipeline breadcrumb to return to the main pipeline.

8. Run the pipeline in **Debug** mode to verify the pipeline executes successfully. 

   ![Pipeline - debug](<../../_media/incremental_copy_pipeline_debug_868e4d.png>)
9. Next, return to the True condition step and delete the **Wait** activity. In the **Activities** toolbox, expand **Move & transform**, and drag-drop a **Copy** activity to the pipeline designer surface. Set the name of the activity to **IncrementalCopyActivity**. 

   ![Copy Activity - name](<../../_media/copy_source_name_807e01.png>)
10. Switch to the **Source** tab in the **Properties** window, and do the following steps:

   1. Specify the SQL MI dataset name for the **Source Dataset** field. 
   2. Select **Query** for **Use Query**.
   3. Enter the following for **Query**.

      ```sql
      DECLARE @from_lsn binary(10), @to_lsn binary(10); 
      SET @from_lsn =sys.fn_cdc_get_min_lsn('dbo_customers'); 
      SET @to_lsn = sys.fn_cdc_map_time_to_lsn('largest less than or equal', GETDATE());
      SELECT * FROM cdc.fn_cdc_get_net_changes_dbo_customers(@from_lsn, @to_lsn, 'all')
      ```

   ![Copy Activity - source settings](<../../_media/copy_source_settings_b29932.png>)

11. Click preview to verify that the query returns the changed rows correctly.

    ![Screenshot shows preview to verify query.](<../../_media/copy_source_preview_297e04.png>)
12. Switch to the **Sink** tab, and specify the Azure Storage dataset for the **Sink Dataset** field.

    ![Screenshot shows the Sink tab.](<../../_media/copy_sink_settings_42505c.png>)
13. Click back to the main pipeline canvas and connect the **Lookup** activity to the **If Condition** activity one by one. Drag the **green** button attached to the **Lookup** activity to the **If Condition** activity.

    ![Connect Lookup and Copy activities](<../../_media/connect_lookup_if_58b31a.png>)
14. Click **Validate** on the toolbar. Confirm that there are no validation errors. Close the **Pipeline Validation Report** window by clicking **>>**.

    ![Validate button](<../../_media/validate_button_802447.png>)
15. Click Debug to test the pipeline and verify that a file is generated in the storage location.

    ![Incremental pipeline debug-2](<../../_media/incremental_copy_pipeline_debug_2_61a678.png>)
16. Publish entities (linked services, datasets, and pipelines) to the Data Factory service by clicking the **Publish all** button. Wait until you see the **Publishing succeeded** message.

    ![Publish button](<../../_media/publish_button_2_a77d0f.png>)
