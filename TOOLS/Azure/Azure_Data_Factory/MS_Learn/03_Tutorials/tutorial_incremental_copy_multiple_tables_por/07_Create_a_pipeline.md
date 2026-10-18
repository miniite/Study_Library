---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_por/07_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to a database in Azure SQL Database using the Azure portal - Create a pipeline

[← Create datasets](<06_Create_datasets.md>) · [Run the pipeline →](<08_Run_the_pipeline.md>) · section 7/11 of [Incrementally load data from multiple tables in SQL Server to a database in Azure SQL Database using the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - In this tutorial, you create an Azure data factory with a pipeline that loads delta data from multiple tables in a SQL Server database to a database in Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The pipeline takes a list of table names as a parameter. The ForEach activity iterates through the list of table names and performs the following operations: 

1. Use the Lookup activity to retrieve the old watermark value (the initial value or the one that was used in the last iteration).

1. Use the Lookup activity to retrieve the new watermark value (the maximum value of the watermark column in the source table).

1. Use the Copy activity to copy data between these two watermark values from the source database to the destination database.

1. Use the StoredProcedure activity to update the old watermark value to be used in the first step of the next iteration. 

### Create the pipeline

1. In the left pane, click **+ (plus)**, and click **Pipeline**.

1. In the General panel under **Properties**, specify **IncrementalCopyPipeline** for **Name**. Then collapse the panel by clicking the Properties icon in the top-right corner.  

1. In the **Parameters** tab, do the following steps: 

    1. Click **+ New**. 
    1. Enter **tableList** for the parameter **name**. 
    1. Select **Array** for the parameter **type**.

1. In the **Activities** toolbox, expand **Iteration & Conditionals**, and drag-drop the **ForEach** activity to the pipeline designer surface. In the **General** tab of the **Properties** window, enter **IterateSQLTables**. 

1. Switch to the **Settings** tab, and enter `@pipeline().parameters.tableList` for **Items**. The ForEach activity iterates through a list of tables and performs the incremental copy operation. 

    ![ForEach activity - settings](<../../_media/foreach_settings_69af68.png>)

1. Select the **ForEach** activity in the pipeline if it isn't already selected. Click the **Edit (Pencil icon)** button.

1. In the **Activities** toolbox, expand **General**, drag-drop the **Lookup** activity to the pipeline designer surface, and enter **LookupOldWaterMarkActivity** for **Name**.

1. Switch to the **Settings** tab of the **Properties** window, and do the following steps: 

    1. Select **WatermarkDataset** for **Source Dataset**.
    1. Select **Query** for **Use Query**. 
    1. Enter the following SQL query for **Query**. 

        ```sql
        select * from watermarktable where TableName  =  '@{item().TABLE_NAME}'
        ```

        ![First Lookup Activity - settings](<../../_media/first_lookup_settings_c7dc9d.png>)
1. Drag-drop the **Lookup** activity from the **Activities** toolbox, and enter **LookupNewWaterMarkActivity** for **Name**.
        
1. Switch to the **Settings** tab.

    1. Select **SourceDataset** for **Source Dataset**. 
    1. Select **Query** for **Use Query**.
    1. Enter the following SQL query for **Query**.

        ```sql    
        select MAX(@{item().WaterMark_Column}) as NewWatermarkvalue from @{item().TABLE_NAME}
        ```
    
        ![Second Lookup Activity - settings](<../../_media/second_lookup_settings_0d3578.png>)
1. Drag-drop the **Copy** activity from the **Activities** toolbox, and enter **IncrementalCopyActivity** for **Name**. 

1. Connect **Lookup** activities to the **Copy** activity one by one. To connect, start dragging at the **green** box attached to the **Lookup** activity and drop it on the **Copy** activity. Release the mouse button when the border color of the Copy activity changes to **blue**.

    ![Connect Lookup activities to Copy activity](<../../_media/connect_lookup_to_copy_22b0c8.png>)
1. Select the **Copy** activity in the pipeline. Switch to the **Source** tab in the **Properties** window. 

    1. Select **SourceDataset** for **Source Dataset**. 
    1. Select **Query** for **Use Query**. 
    1. Enter the following SQL query for **Query**.

        ```sql
        select * from @{item().TABLE_NAME} where @{item().WaterMark_Column} > '@{activity('LookupOldWaterMarkActivity').output.firstRow.WatermarkValue}' and @{item().WaterMark_Column} <= '@{activity('LookupNewWaterMarkActivity').output.firstRow.NewWatermarkvalue}'        
        ```

        ![Copy Activity - source settings](<../../_media/copy_source_settings_a8116f.png>)
1. Switch to the **Sink** tab, and select **SinkDataset** for **Sink Dataset**. 
        
1. Do the following steps:

    1. In the **Dataset properties**, for **SinkTableName** parameter, enter `@{item().TABLE_NAME}`.
    1. For **Stored Procedure Name** property, enter `@{item().StoredProcedureNameForMergeOperation}`.
    1. For **Table type** property, enter `@{item().TableType}`.
    1. For **Table type parameter name**, enter `@{item().TABLE_NAME}`.

        ![Copy Activity - parameters](<../../_media/copy_activity_parameters_4590a0.png>)
1. Drag-and-drop the **Stored Procedure** activity from the **Activities** toolbox to the pipeline designer surface. Connect the **Copy** activity to the **Stored Procedure** activity. 

1. Select the **Stored Procedure** activity in the pipeline, and enter **StoredProceduretoWriteWatermarkActivity** for **Name** in the **General** tab of the **Properties** window. 

1. Switch to the **SQL Account** tab, and select **AzureSqlDatabaseLinkedService** for **Linked Service**.

    ![Stored Procedure Activity - SQL Account](<../../_media/sproc_activity_sql_account_22f167.png>)
1. Switch to the **Stored Procedure** tab, and do the following steps:

    1. For **Stored procedure name**, select `[dbo].[usp_write_watermark]`. 
    1. Select **Import parameter**. 
    1. Specify the following values for the parameters: 

        | Name | Type | Value | 
        | ---- | ---- | ----- |
        | LastModifiedtime | DateTime | `@{activity('LookupNewWaterMarkActivity').output.firstRow.NewWatermarkvalue}` |
        | TableName | String | `@{activity('LookupOldWaterMarkActivity').output.firstRow.TableName}` |
    
        ![Stored Procedure Activity - stored procedure settings](<../../_media/sproc_activity_sproc_settings_df524c.png>)
1. Select **Publish All** to publish the entities you created to the Data Factory service. 

1. Wait until you see the **Successfully published** message. To see the notifications, click the **Show Notifications** link. Close the notifications window by clicking **X**.
