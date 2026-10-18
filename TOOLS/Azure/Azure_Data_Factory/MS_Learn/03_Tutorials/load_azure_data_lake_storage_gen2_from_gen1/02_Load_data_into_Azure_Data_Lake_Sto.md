---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_azure_data_lake_storage_gen2_from_gen1/02_Load_data_into_Azure_Data_Lake_Sto"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-storage-gen2-from-gen1"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Azure Data Lake Storage Gen1 to Gen2 with Azure Data Factory - Load data into Azure Data Lake Storage Gen2

[← Prerequisites](<01_Prerequisites.md>) · [Best practices →](<03_Best_practices.md>) · section 2/3 of [Copy data from Azure Data Lake Storage Gen1 to Gen2 with Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use Azure Data Factory to copy data from Azure Data Lake Storage Gen1 to Gen2
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-storage-gen2-from-gen1](https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-storage-gen2-from-gen1); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. On the home page, select the **Ingest** tile to launch the copy data tool. 

   ![Screenshot that shows the ADF home page.](<../../_media/get_started_page_5cb5e1.png>)

2. On the **Properties** page, choose **Built-in copy task** under **Task type**, and choose **Run once now** under **Task cadence or task schedule**, then select **Next**.

3. On the **Source data store** page, select **+ New connection**.
    
4. Select **Azure Data Lake Storage Gen1** from the connector gallery, and select **Continue**.
    
    ![Screenshot showing the page of selecting the Azure Data Lake Storage Gen1 connection.](<../../_media/source_data_store_page_adls_gen1_b0ba68.png>)
    
5. On the **New connection (Azure Data Lake Storage Gen1)** page, follow these steps:
   1. Select your Data Lake Storage Gen1 for the account name, and specify or validate the **Tenant**.
   1. Select **Test connection** to validate the settings. Then select **Create**.
  
   > **Important**
   > In this walk-through, you use a managed identity for Azure resources to authenticate your Azure Data Lake Storage Gen1. To grant the managed identity the proper permissions in Azure Data Lake Storage Gen1, follow [these instructions](<../../05_Connectors_and_Data_Movement/connector_azure_data_lake_store/_index.md>).
   
   ![Screenshot showing the configuration of the Azure Data Lake Storage Gen1 connection.](<../../_media/specify_adls_gen1_account_fe8246.png>)
      
6. On the **Source data store** page, complete the following steps. 
    1. Select the newly created connection in the **Connection** section.
    1. Under **File or folder**, browse to the folder and file that you want to copy over. Select the folder or file, and select **OK**.
    1. Specify the copy behavior by selecting the **Recursively** and **Binary copy** options. Select **Next**.
    
    ![Screenshot showing the source data store page.](<../../_media/source_data_store_page_839d25.png>)
    
7. On the **Destination data store** page, select **+ New connection** > **Azure Data Lake Storage Gen2** > **Continue**.

    ![Screenshot showing the page of selecting the Azure Data Lake Storage Gen2 connection.](<../../_media/destination_data_store_page_adls_gen2_571976.png>)

8. On the **New connection (Azure Data Lake Storage Gen2)** page, follow these steps:
   1. Select your Data Lake Storage Gen2 capable account from the **Storage account name** drop-down list.
   1. Select **Create** to create the connection. 

   ![Screenshot showing the configuration of the Azure Data Lake Storage Gen2 connection.](<../../_media/specify_adls_gen2_account_cab307.png>)

9. On the **Destination data store** page, complete the following steps. 
    1. Select the newly created connection in the **Connection** block. 
    1. Under **Folder path**, enter **copyfromadlsgen1** as the output folder name, and select **Next**. Data Factory creates the corresponding Azure Data Lake Storage Gen2 file system and subfolders during copy if they don't exist.

    ![Screenshot showing the destination data store page.](<../../_media/destination_data_store_page_fe41c5.png>)

10. On the **Settings** page, specify **CopyFromADLSGen1ToGen2** for the **Task name** field, then select **Next** to use the default settings.

11. On the **Summary** page, review the settings, and select **Next**.

    ![Screenshot showing the Summary page.](<../../_media/copy_summary_ba32b5.png>)

12. On the **Deployment page**, select **Monitor** to monitor the pipeline.

    ![Screenshot showing the Deployment page.](<../../_media/deployment_page_3ef984.png>)

13. Notice that the **Monitor** tab on the left is automatically selected. The **Pipeline name** column includes links to view activity run details and to rerun the pipeline.

    ![Screenshot showing the page of monitoring pipeline runs.](<../../_media/monitor_pipeline_runs_f2eb69.png>)

14. To view activity runs that are associated with the pipeline run, select the link in the **Pipeline name** column. There's only one activity (copy activity) in the pipeline, so you see only one entry. To switch back to the pipeline runs view, select the **All pipeline runs** link in the breadcrumb menu at the top. Select **Refresh** to refresh the list. 

    ![Screenshot showing the page of monitoring activity runs.](<../../_media/monitor_activity_runs_acdcbe.png>)

15. To monitor the execution details for each copy activity, select the **Details** link (eyeglasses image) under the **Activity name** column in the activity monitoring view. You can monitor details like the volume of data copied from the source to the sink, data throughput, execution steps with corresponding duration, and used configurations.

    ![Screenshot showing the activity run details.](<../../_media/monitor_activity_run_details_b54311.png>)

16. Verify that the data is copied into your Azure Data Lake Storage Gen2 account.
