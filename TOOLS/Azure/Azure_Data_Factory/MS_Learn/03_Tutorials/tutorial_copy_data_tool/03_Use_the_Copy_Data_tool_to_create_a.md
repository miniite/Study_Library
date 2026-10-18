---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_copy_data_tool/03_Use_the_Copy_Data_tool_to_create_a"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-tool"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Azure Blob storage to a SQL Database by using the Copy Data tool - Use the Copy Data tool to create a pipeline

[← Create a data factory](<02_Create_a_data_factory.md>) · [overview ↑](<_index.md>) · section 3/3 of [Copy data from Azure Blob storage to a SQL Database by using the Copy Data tool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Create an Azure Data Factory and then use the Copy Data tool to copy data from Azure Blob storage to a SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-tool](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. On the home page of Azure Data Factory, select the **Ingest** tile to launch the Copy Data tool.

   ![Screenshot that shows the Azure Data Factory home page.](<../../_media/get_started_page_c2ecf8.png>)

1. On the **Properties** page of the Copy Data tool, choose **Built-in copy task** under **Task type**, then select **Next**.

     ![Screenshot that shows the Properties page.](<../../_media/copy_data_tool_properties_page_59f220.png>)
    
1. On the **Source data store** page, complete the following steps:

   a. Select **+ Create new connection** to add a connection.

   b. Select **Azure Blob Storage** from the gallery, and then select **Continue**.

   c. On the **New connection (Azure Blob Storage)** page, select your Azure subscription from the **Azure subscription** list, and select your storage account from the **Storage account name** list. Test connection and then select **Create**.

   d. Select the newly created linked service as source in the **Connection** block.

   e. In the **File or folder** section, select **Browse** to navigate to the **adfv2tutorial** folder, select the **inputEmp.txt** file, then select **OK**.

   f. Select **Next** to move to next step.

   ![Screenshot of the page to Configure the source.](<../../_media/source_data_store_ad2ee9.png>)

1. On the **File format settings** page, enable the checkbox for *First row as header*. Notice that the tool automatically detects the column and row delimiters, and you can preview data and view the schema of the input data by selecting **Preview data** button on this page. Then select **Next**. 

   ![Screenshot of the File format settings.](<../../_media/file_format_settings_page_c1c615.png>)

1. On the **Destination data store** page, completes the following steps:

   a. Select **+ Create new connection** to add a connection.

   b. Select **Azure SQL Database** from the gallery, and then select **Continue**.

   c. On the **New connection (Azure SQL Database)** page, select your Azure subscription, server name and database name from the dropdown list. Then select **SQL authentication** under **Authentication type**, specify the username and password. Test connection and select **Create**.

   ![Screenshot of the Configure Azure SQL Database page.](<../../_media/config_azure_sql_db_7a7f72.png>)

   d. Select the newly created linked service as sink, then select **Next**.

1. On the **Destination data store** page, select **Use existing table** and select the `dbo.emp` table. Then select **Next**.

1. On the **Column mapping** page, notice that the second and the third columns in the input file are mapped to the **FirstName** and **LastName** columns of the **emp** table. Adjust the mapping to make sure that there is no error, and then select **Next**.

   ![Screenshot of the column mapping page.](<../../_media/column_mapping_9d6fb8.png>)

1. On the **Settings** page, under **Task name**, enter **CopyFromBlobToSqlPipeline**, and then select **Next**.

   ![Screenshot of the settings.](<../../_media/settings_b413ce.png>)

1. On the **Summary** page, review the settings, and then select **Next**.

1. On the **Deployment** page, select **Monitor** to monitor the pipeline (task).

   ![Screenshot of Monitoring the pipeline.](<../../_media/monitor_pipeline_5c36c5.png>)

1. On the Pipeline runs page, select **Refresh** to refresh the list. Select the link under **Pipeline name** to view activity run details or rerun the pipeline. 

   ![Screenshot of the Pipeline run.](<../../_media/pipeline_run_cac0c0.png>)

1. On the "Activity runs" page, select the **Details** link (eyeglasses icon) under **Activity name** column for more details about copy operation. To go back to the "Pipeline runs" view, select the **All pipeline runs** link in the breadcrumb menu. To refresh the view, select **Refresh**.

   ![Screenshot of monitoring activity runs.](<../../_media/activity_monitoring_43e839.png>)

1. Verify that the data is inserted into the **dbo.emp** table in your SQL Database.

1. Select the **Author** tab on the left to switch to the editor mode. You can update the linked services, datasets, and pipelines that were created via the tool by using the editor. For details on editing these entities in the Data Factory UI, see [the Azure portal version of this tutorial](<../tutorial_copy_data_portal/_index.md>).

   ![Screenshot of the Select Author tab.](<../../_media/author_tab_28dd3d.png>)

## Related content

The pipeline in this sample copies data from Blob storage to a SQL Database. You learned how to:

> [!div class="checklist"]
> * Create a data factory.
> * Use the Copy Data tool to create a pipeline.
> * Monitor the pipeline and activity runs.

Advance to the following tutorial to learn how to copy data from on-premises to the cloud:

>[!div class="nextstepaction"]
>[Copy data from on-premises to the cloud](<../tutorial_hybrid_copy_data_tool/_index.md>)
