---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_portal/04_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from Azure SQL Database to Azure Blob storage using the Azure portal - Create a pipeline

[← Create a data factory](<03_Create_a_data_factory.md>) · [Trigger a pipeline run →](<05_Trigger_a_pipeline_run.md>) · section 4/7 of [Incrementally load data from Azure SQL Database to Azure Blob storage using the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - In this tutorial, you create an Azure Data Factory with a pipeline that loads delta data from a table in Azure SQL Database to Azure Blob storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you create a pipeline with two Lookup activities, one Copy activity, and one StoredProcedure activity chained in one pipeline.

1. On the home page of Data Factory UI, click the **Orchestrate** tile.

   ![Screenshot that shows the data factory home page with the Orchestrate button highlighted.](<../../_media/orchestrate_93a646.png>)
   
3. In the General panel under **Properties**, specify **IncrementalCopyPipeline** for **Name**. Then collapse the panel by clicking the Properties icon in the top-right corner.

4. Let's add the first lookup activity to get the old watermark value. In the **Activities** toolbox, expand **General**, and drag-drop the **Lookup** activity to the pipeline designer surface. Change the name of the activity to **LookupOldWaterMarkActivity**.

   ![First lookup activity - name](<../../_media/first_lookup_name_526468.png>)
5. Switch to the **Settings** tab, and click **+ New** for **Source Dataset**. In this step, you create a dataset to represent data in the **watermarktable**. This table contains the old watermark that was used in the previous copy operation.

6. In the **New Dataset** window, select **Azure SQL Database**, and click **Continue**. You see a new window opened for the dataset.

7. In the **Set properties** window for the dataset, enter **WatermarkDataset** for **Name**.

8. For **Linked Service**, select **New**, and then do the following steps:

    1. Enter **AzureSqlDatabaseLinkedService** for **Name**.
    2. Select your server for **Server name**.
    3. Select your **Database name** from the dropdown list.
    4. Enter your **User name** & **Password**.
    5. To test connection to the your SQL database, click **Test connection**.
    6. Click **Finish**.
    7. Confirm that **AzureSqlDatabaseLinkedService** is selected for **Linked service**.

        ![New linked service window](<../../_media/azure_sql_linked_service_settings_77dfcd.png>)
    8. Select **Finish**.
9. In the **Connection** tab, select **[dbo].[watermarktable]** for **Table**. If you want to preview data in the table, click **Preview data**.

	![Watermark dataset - connection settings](<../../_media/watermark_dataset_connection_settings_2c6a4f.png>)
10. Switch to the pipeline editor by clicking the pipeline tab at the top or by clicking the name of the pipeline in the tree view on the left. In the properties window for the **Lookup** activity, confirm that **WatermarkDataset** is selected for the **Source Dataset** field.

11. In the **Activities** toolbox, expand **General**, and drag-drop another **Lookup** activity to the pipeline designer surface, and set the name to **LookupNewWaterMarkActivity** in the **General** tab of the properties window. This Lookup activity gets the new watermark value from the table with the source data to be copied to the destination.

12. In the properties window for the second **Lookup** activity, switch to the **Settings** tab, and click **New**. You create a dataset to point to the source table that contains the new watermark value (maximum value of LastModifyTime).

13. In the **New Dataset** window, select **Azure SQL Database**, and click **Continue**.
14. In the **Set properties** window, enter **SourceDataset** for **Name**. Select **AzureSqlDatabaseLinkedService** for **Linked service**.
15. Select **[dbo].[data_source_table]** for Table. You specify a query on this dataset later in the tutorial. The query takes the precedence over the table you specify in this step.
16. Select **Finish**.
17. Switch to the pipeline editor by clicking the pipeline tab at the top or by clicking the name of the pipeline in the tree view on the left. In the properties window for the **Lookup** activity, confirm that **SourceDataset** is selected for the **Source Dataset** field.
18. Select **Query** for the **Use Query** field, and enter the following query: you are only selecting the maximum value of **LastModifytime** from the **data_source_table**. Please make sure you have also checked **First row only**.

    ```sql
    select MAX(LastModifytime) as NewWatermarkvalue from data_source_table
    ```

    ![Second lookup activity - query](<../../_media/query_for_new_watermark_01cb50.png>)
19. In the **Activities** toolbox, expand **Move & Transform**, and drag-drop the **Copy** activity from the Activities toolbox, and set the name to **IncrementalCopyActivity**.

20. **Connect both Lookup activities to the Copy activity** by dragging the **green button** attached to the Lookup activities to the Copy activity. Release the mouse button when you see the border color of the Copy activity changes to blue.

    ![Connection Lookup activities to Copy activity](<../../_media/connection_lookups_to_copy_4ca8a0.png>)
21. Select the **Copy activity** and confirm that you see the properties for the activity in the **Properties** window.

22. Switch to the **Source** tab in the **Properties** window, and do the following steps:

    1. Select **SourceDataset** for the **Source Dataset** field.
    2. Select **Query** for the **Use Query** field.
    3. Enter the following SQL query for the **Query** field.

        ```sql
        select * from data_source_table where LastModifytime > '@{activity('LookupOldWaterMarkActivity').output.firstRow.WatermarkValue}' and LastModifytime <= '@{activity('LookupNewWaterMarkActivity').output.firstRow.NewWatermarkvalue}'
        ```

        ![Copy activity - source](<../../_media/copy_activity_source_2667aa.png>)
23. Switch to the **Sink** tab, and click **+ New** for the **Sink Dataset** field.

24. In this tutorial sink data store is of type Azure Blob Storage. Therefore, select **Azure Blob Storage**, and click **Continue** in the **New Dataset** window.
25. In the **Select Format** window, select the format type of your data, and click **Continue**.
25. In the **Set Properties** window, enter **SinkDataset** for **Name**. For **Linked Service**, select **+ New**. In this step, you create a connection (linked service) to your **Azure Blob storage**.
26. In the **New Linked Service (Azure Blob Storage)** window, do the following steps:

    1. Enter **AzureStorageLinkedService** for **Name**.
    2. Select your Azure Storage account for **Storage account name**.
    3. Test Connection and then click **Finish**.

27. In the **Set Properties** window, confirm that **AzureStorageLinkedService** is selected for **Linked service**. Then select **Finish**.
28. Go to the **Connection** tab of SinkDataset and do the following steps:
    1. For the **File path** field, enter **adftutorial/incrementalcopy**. **adftutorial** is the blob container name and **incrementalcopy** is the folder name. This snippet assumes that you have a blob container named adftutorial in your blob storage. Create the container if it doesn't exist, or set it to the name of an existing one. Azure Data Factory automatically creates the output folder **incrementalcopy** if it does not exist. You can also use the **Browse** button for the **File path** to navigate to a folder in a blob container.
    2. For the **File** part of the **File path** field, select **Add dynamic content [Alt+P]**, and then enter `@CONCAT('Incremental-', pipeline().RunId, '.txt')`in the opened window. Then select **Finish**. The file name is dynamically generated by using the expression. Each pipeline run has a unique ID. The Copy activity uses the run ID to generate the file name.

28. Switch to the **pipeline** editor by clicking the pipeline tab at the top or by clicking the name of the pipeline in the tree view on the left.
29. In the **Activities** toolbox, expand **General**, and drag-drop the **Stored Procedure** activity from the **Activities** toolbox to the pipeline designer surface. **Connect** the green (Success) output of the **Copy** activity to the **Stored Procedure** activity.

24. Select **Stored Procedure Activity** in the pipeline designer, change its name to **StoredProceduretoWriteWatermarkActivity**.

25. Switch to the **SQL Account** tab, and select **AzureSqlDatabaseLinkedService** for **Linked service**.

26. Switch to the **Stored Procedure** tab, and do the following steps:

    1. For **Stored procedure name**, select **usp_write_watermark**.
    2. To specify values for the stored procedure parameters, click **Import parameter**, and enter following values for the parameters:

        | Name | Type | Value |
        | ---- | ---- | ----- |
        | LastModifiedtime | DateTime | @{activity('LookupNewWaterMarkActivity').output.firstRow.NewWatermarkvalue} |
        | TableName | String | @{activity('LookupOldWaterMarkActivity').output.firstRow.TableName} |

        ![Stored Procedure Activity - stored procedure settings](<../../_media/sproc_activity_stored_procedure_settings_9b65ad.png>)
27. To validate the pipeline settings, click **Validate** on the toolbar. Confirm that there are no validation errors. To close the **Pipeline Validation Report** window, click >>.   

28. Publish entities (linked services, datasets, and pipelines) to the Azure Data Factory service by selecting the **Publish All** button. Wait until you see a message that the publishing succeeded.
