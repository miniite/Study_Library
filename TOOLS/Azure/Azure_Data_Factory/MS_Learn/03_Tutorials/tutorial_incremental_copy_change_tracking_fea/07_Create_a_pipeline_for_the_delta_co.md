---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_tracking_fea/07_Create_a_pipeline_for_the_delta_co"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal - Create a pipeline for the delta copy

[← Create a pipeline for the full copy](<06_Create_a_pipeline_for_the_full_cop.md>) · [overview ↑](<_index.md>) · section 7/7 of [Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to create a data factory with a pipeline that loads delta data based on change tracking information from Azure SQL Database and moves it to Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In the following procedure, you create a pipeline with activities and run it periodically. When you run the pipeline:

- The *lookup activities* get the old and new `SYS_CHANGE_VERSION` values from Azure SQL Database and pass them to the copy activity. 
- The *copy activity* copies the inserted, updated, or deleted data between the two `SYS_CHANGE_VERSION` values from Azure SQL Database to Azure Blob Storage. 
- The *stored procedure activity* updates the value of `SYS_CHANGE_VERSION` for the next pipeline run.

1. In the Data Factory UI, switch to the **Author** tab. Select **+**, and then select **Pipeline** > **Pipeline**.
   
   ![Screenshot that shows how to create a pipeline in a data factory.](<../../_media/new_pipeline_menu_2_44fafd.png>)
2. A new tab appears for configuring the pipeline. The pipeline also appears in the tree view. In the **Properties** window, change the name of the pipeline to **IncrementalCopyPipeline**.
3. Expand **General** in the **Activities** toolbox. Drag the lookup activity to the pipeline designer surface, or search in the **Search activities** box. Set the name of the activity to **LookupLastChangeTrackingVersionActivity**. This activity gets the change tracking version used in the last copy operation that's stored in the `table_store_ChangeTracking_version` table.
4. Switch to the **Settings** tab in the **Properties** window. For **Source Dataset**, select **ChangeTrackingDataset**.
5. Drag the lookup activity from the **Activities** toolbox to the pipeline designer surface. Set the name of the activity to **LookupCurrentChangeTrackingVersionActivity**. This activity gets the current change tracking version.
6. Switch to the **Settings** tab in the **Properties** window, and then take the following steps:

   1. For **Source dataset**, select **SourceDataset**.
   2. For **Use query**, select **Query**.
   3. For **Query**, enter the following SQL query:
   
      ```sql
      SELECT CHANGE_TRACKING_CURRENT_VERSION() as CurrentChangeTrackingVersion
      ```

    ![Screenshot that shows a query added to the Settings tab in the Properties window.](<../../_media/second_lookup_activity_settings_a8b4f9.png>)
7. In the **Activities** toolbox, expand **Move & transform**. Drag the copy data activity to the pipeline designer surface. Set the name of the activity to **IncrementalCopyActivity**. This activity copies the data between the last change tracking version and the current change tracking version to the destination data store.
8. Switch to the **Source** tab in the **Properties** window, and then take the following steps:

   1. For **Source dataset**, select **SourceDataset**.
   2. For **Use query**, select **Query**.
   3. For **Query**, enter the following SQL query:

      ```sql
      SELECT data_source_table.PersonID,data_source_table.Name,data_source_table.Age, CT.SYS_CHANGE_VERSION, SYS_CHANGE_OPERATION from data_source_table RIGHT OUTER JOIN CHANGETABLE(CHANGES data_source_table, @{activity('LookupLastChangeTrackingVersionActivity').output.firstRow.SYS_CHANGE_VERSION}) AS CT ON data_source_table.PersonID = CT.PersonID where CT.SYS_CHANGE_VERSION <= @{activity('LookupCurrentChangeTrackingVersionActivity').output.firstRow.CurrentChangeTrackingVersion}
      ```

   ![Screenshot that shows a query added to the Source tab in the Properties window.](<../../_media/inc_copy_source_settings_69ce9c.png>)
   
9. Switch to the **Sink** tab. For **Sink Dataset**, select **SinkDataset**.
10. Connect both lookup activities to the copy activity one by one. Drag the green button that's attached to the lookup activity to the copy activity.
11. Drag the stored procedure activity from the **Activities** toolbox to the pipeline designer surface. Set the name of the activity to **StoredProceduretoUpdateChangeTrackingActivity**. This activity updates the change tracking version in the `table_store_ChangeTracking_version` table.
12. Switch to the **Settings** tab, and then take the following steps:
	
	1. For **Linked service**, select **AzureSqlDatabaseLinkedService**.
	2. For **Stored procedure name**, select **Update_ChangeTracking_Version**.  
	3. Select **Import**.
	4. In the **Stored procedure parameters** section, specify the following values for the parameters:

      | Name | Type | Value |
      | ---- | ---- | ----- |
      | `CurrentTrackingVersion` | Int64 | `@{activity('LookupCurrentChangeTrackingVersionActivity').output.firstRow.CurrentChangeTrackingVersion}` |
      | `TableName` | String | `@{activity('LookupLastChangeTrackingVersionActivity').output.firstRow.TableName}` |

      ![Screenshot that shows setting parameters for the stored procedure activity.](<../../_media/stored_procedure_parameters_4e65dd.png>)
   
13. Connect the copy activity to the stored procedure activity. Drag the green button that's attached to the copy activity to the stored procedure activity.
14. Select **Validate** on the toolbar. Confirm that there are no validation errors. Close the **Pipeline Validation Report** window.
15. Publish entities (linked services, datasets, and pipelines) to the Data Factory service by selecting the **Publish all** button. Wait until the **Publishing succeeded** message appears.

    ![Screenshot that shows the button for publishing all entities for a data factory.](<../../_media/publish_button_2_6df49e.png>)  

### Run the incremental copy pipeline

1. Select **Add trigger** on the toolbar for the pipeline, and then select **Trigger now**.

    ![Screenshot that shows the option for triggering an incremental copy now.](<../../_media/trigger_now_menu_2_4a52c2.png>)
2. In the **Pipeline Run** window, select **OK**.

### Monitor the incremental copy pipeline

1. Select the **Monitor** tab. The pipeline run and its status appear in the list. To refresh the list, select **Refresh**.

   ![Screenshot that shows pipeline runs for a data factory.](<../../_media/inc_copy_pipeline_runs_06120f.png>)
1. To view activity runs associated with the pipeline run, select the **IncrementalCopyPipeline** link in the **Pipeline name** column. The activity runs appear in a list.

   ![Screenshot that shows activity runs for a data factory.](<../../_media/inc_copy_activity_runs_f3e694.png>)

### Review the results

The second file appears in the *incchgtracking* folder of the *adftutorial* container.

![Screenshot that shows the output file from an incremental copy.](<../../_media/incremental_copy_output_file_b4f947.png>)

The file should have only the delta data from your database. The record with `U` is the updated row in the database, and `I` is the one added row.

```
PersonID,Name,Age,SYS_CHANGE_VERSION,SYS_CHANGE_OPERATION
1,update,10,2,U
6,new,50,1,I
```
The first three columns are changed data from `data_source_table`. The last two columns are the metadata from the table for the change tracking system. The fourth column is the `SYS_CHANGE_VERSION` value for each changed row. The fifth column is the operation: `U` = update, `I` = insert. For details about the change tracking information, see [CHANGETABLE](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/changetable-transact-sql).

```
==================================================================
PersonID Name    Age    SYS_CHANGE_VERSION    SYS_CHANGE_OPERATION
==================================================================
1        update  10            2                                 U
6        new     50	       1                            	 I
```

## Related content

Advance to the following tutorial to learn about copying only new and changed files, based on `LastModifiedDate`:

> [!div class="nextstepaction"]
> [Incrementally copy new and changed files based on LastModifiedDate by using the Copy Data tool](<../tutorial_incremental_copy_lastmodified_copy_d/_index.md>)
