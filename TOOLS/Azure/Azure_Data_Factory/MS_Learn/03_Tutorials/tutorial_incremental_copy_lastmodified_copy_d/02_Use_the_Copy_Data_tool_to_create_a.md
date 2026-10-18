---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_lastmodified_copy_d/02_Use_the_Copy_Data_tool_to_create_a"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-lastmodified-copy-data-tool"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally copy new and changed files based on LastModifiedDate by using the Copy Data tool - Use the Copy Data tool to create a pipeline

[← Prerequisites + Create a data factory](<01_Prerequisites_Create_a_data_factor.md>) · [overview ↑](<_index.md>) · section 2/2 of [Incrementally copy new and changed files based on LastModifiedDate by using the Copy Data tool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Create an Azure data factory and then use the Copy Data tool to incrementally load new files based on LastModifiedDate.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-lastmodified-copy-data-tool](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-lastmodified-copy-data-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. On the Azure Data Factory home page, select the **Ingest** tile to open the Copy Data tool:

   ![Screenshot that shows the ADF home page.](<../../_media/get_started_page_c2ecf8.png>)

2. On the **Properties** page, take the following steps:

    1. Under **Task type**, select **Built-in copy task**.

    1. Under **Task cadence or task schedule**, select **Tumbling window**.

    1. Under **Recurrence**, enter **15 Minute(s)**.

    1. Select **Next**.

    ![Copy data properties page](<../../_media/copy_data_tool_properties_page_2604d1.png>)

3. On the **Source data store** page, complete these steps:

    1. Select  **+ New connection** to add a connection.

    1. Select **Azure Blob Storage** from the gallery, and then select **Continue**:

        ![Select Azure Blog Storage](<../../_media/source_data_store_page_select_blob_9a4509.png>)

    1. On the **New connection (Azure Blob Storage)** page, select your Azure subscription from the **Azure subscription** list and your storage account from the **Storage account name** list. Test the connection and then select **Create**.

    1. Select the newly created connection in the **Connection** block.

    1. In the **File or folder** section, select **Browse** and choose the **source** folder, and then select **OK**.

    1. Under **File loading behavior**, select **Incremental load: LastModifiedDate**, and choose **Binary copy**.
    
    1. Select **Next**.

    ![Screenshot that shows the 'Source data store' page.](<../../_media/source_data_store_page_633e7f.png>)

4. On the **Destination data store** page, complete these steps:
    1. Select the **AzureBlobStorage** connection that you created. This is the same storage account as the source data store.

    1. In the **Folder path** section, browse for and select the **destination** folder, and then select **OK**.

    1. Select **Next**.

    ![Screenshot that shows the 'Destination data store' page.](<../../_media/destination_data_store_page_f4e0dd.png>)

5. On the **Settings** page, under **Task name**, enter **DeltaCopyFromBlobPipeline**, then select **Next**. Data Factory creates a pipeline with the specified task name.

    ![Screenshot that shows the Settings page.](<../../_media/settings_page_dd0c68.png>)

6. On the **Summary** page, review the settings and then select **Next**.

    ![Summary page](<../../_media/summary_page_0d641c.png>)

7. On the **Deployment** page, select **Monitor** to monitor the pipeline (task).

    ![Deployment page](<../../_media/deployment_page_ea2fbd.png>)

8. Notice that the **Monitor** tab on the left is automatically selected. The application switches to the **Monitor** tab. You see the status of the pipeline. Select **Refresh** to refresh the list. Select the link under **Pipeline name** to view activity run details or to run the pipeline again.

    ![Refresh the list and view activity run details](<../../_media/monitor_pipeline_runs_1_982996.png>)

9. There's only one activity (the copy activity) in the pipeline, so you see only one entry. For details about the copy operation, on the **Activity runs** page, select the **Details** link (the eyeglasses icon) in the **Activity name** column. For details about the properties, see [Copy activity overview](<../../05_Connectors_and_Data_Movement/copy_activity_overview/_index.md>).

    ![Copy activity in the pipeline](<../../_media/monitor_pipeline_runs2_950843.png>)

    Because there are no files in the source container in your Blob storage account, you won't see any files copied to the destination container in the account:

    ![No files in source container or destination container](<../../_media/monitor_pipeline_runs3_5e1fbe.png>)

10. Create an empty text file and name it **file1.txt**. Upload this text file to the source container in your storage account. You can use various tools to perform these tasks, like [Azure Storage Explorer](https://storageexplorer.com/).

    ![Create file1.txt and upload it to the source container](<../../_media/monitor_pipeline_runs3_1_851ef1.png>)

11. To go back to the **Pipeline runs** view, select **All pipeline runs** link in the breadcrumb menu on the **Activity runs** page, and wait for the same pipeline to be automatically triggered again.  

12. When the second pipeline run completes, follow the same steps mentioned previously to review the activity run details.  

    You'll see that one file (file1.txt) has been copied from the source container to the destination container of your Blob storage account:

    ![file1.txt has been copied from the source container to the destination container](<../../_media/monitor_pipeline_runs6_b212d8.png>)

13. Create another empty text file and name it **file2.txt**. Upload this text file to the source container in your Blob storage account.

14. Repeat steps 11 and 12 for the second text file. You'll see that only the new file (file2.txt) was copied from the source container to the destination container of your storage account during this pipeline run.  

    You can also verify that only one file has been copied by using [Azure Storage Explorer](https://storageexplorer.com/) to scan the files:

    ![Scan files by using Azure Storage Explorer](<../../_media/monitor_pipeline_runs8_101fb8.png>)

## Related content

Go to the following tutorial to learn how to transform data by using an Apache Spark cluster on Azure:

> [!div class="nextstepaction"]
>[Transform data in the cloud by using an Apache Spark cluster](<../tutorial_transform_data_spark_portal/_index.md>)
