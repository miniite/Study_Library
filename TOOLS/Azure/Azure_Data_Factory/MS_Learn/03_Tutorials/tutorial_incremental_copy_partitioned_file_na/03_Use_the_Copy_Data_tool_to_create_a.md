---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_partitioned_file_na/03_Use_the_Copy_Data_tool_to_create_a"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-partitioned-file-name-copy-data-tool"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally copy new files based on time partitioned file name by using the Copy Data tool - Use the Copy Data tool to create a pipeline

[← Create a data factory](<02_Create_a_data_factory.md>) · [overview ↑](<_index.md>) · section 3/3 of [Incrementally copy new files based on time partitioned file name by using the Copy Data tool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Create an Azure data factory and then use the Copy Data tool to incrementally load new files only based on time partitioned file name.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-partitioned-file-name-copy-data-tool](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-partitioned-file-name-copy-data-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. On the Azure Data Factory home page, select the **Ingest** title to launch the Copy Data tool.

   ![Screenshot that shows the ADF home page.](<../../_media/get_started_page_c2ecf8.png>)

2. On the **Properties** page, take the following steps:
    1. Under **Task type**, choose **Built-in copy task**.

    1. Under **Task cadence or task schedule**, select **Tumbling window**.

    1. Under **Recurrence**, enter **1 Hour(s)**.

    1. Select **Next**.

    ![Properties page](<../../_media/copy_data_tool_properties_page_6ffb21.png>)
3. On the **Source data store** page, complete the following steps:

    a. Select **+ New connection** to add a connection.
    
    b. Select **Azure Blob Storage** from the gallery, and then select **Continue**.
    
    c. On the **New connection (Azure Blob Storage)** page, enter a name for the connection. Select your Azure subscription, and select your storage account from the **Storage account name** list. Test connection and then select **Create**.

    ![Source data store page](<../../_media/source_data_store_page_connection_41aebd.png>)

    d. On the **Source data store** page, select the newly created connection in the **Connection** section.

    e. In the **File or folder** section, browse and select the **source** container, then select **OK**.

    f. Under **File loading behavior**, select **Incremental load: time-partitioned folder/file names**.

    g. Write the dynamic folder path as **source/{year}/{month}/{day}/{hour}/**, and change the format as shown in the following screenshot. 
    
    h. Check **Binary copy** and select **Next**.

    ![Screenshot that shows the configuration of Source data store page.](<../../_media/source_data_store_page_f421f8.png>)

4. On the **Destination data store** page, complete the following steps:
    1. Select the **AzureBlobStorage**, which is the same storage account as data source store.

    1. Browse and select the **destination** folder, then select **OK**.

    1. Write the dynamic folder path as **destination/{year}/{month}/{day}/{hour}/**, and change the format as shown in the following screenshot.

    1. Select **Next**.

    ![Screenshot that shows the configuration of Destination data store page.](<../../_media/destination_data_store_53f035.png>)

5. On the **Settings** page, under **Task name**, enter **DeltaCopyFromBlobPipeline**, and then select **Next**. The Data Factory UI creates a pipeline with the specified task name.

    ![Screenshot that shows the configuration of settings page.](<../../_media/settings_page_9ad184.png>)

6. On the **Summary** page, review the settings, and then select **Next**.

    ![Summary page](<../../_media/summary_page_57bce8.png>)

7. On the **Deployment** page, select **Monitor** to monitor the pipeline (task).
    ![Deployment page](<../../_media/deployment_page_c6d2bd.png>)

8. Notice that the **Monitor** tab on the left is automatically selected.  You need wait for the pipeline run when it is triggered automatically (about after one hour). When it runs, select the pipeline name link **DeltaCopyFromBlobPipeline** to view activity run details or rerun the pipeline. Select **Refresh** to refresh the list.

    ![Screenshot shows the Pipeline runs pane.](<../../_media/monitor_pipeline_runs_1_a4e679.png>)
9. There's only one activity (copy activity) in the pipeline, so you see only one entry. Adjust the column width of the **Source** and **Destination** columns (if necessary) to display more details, you can see the source file (file1.txt) has been copied from  *source/2021/07/15/06/* to *destination/2021/07/15/06/* with the same file name. 

    ![Screenshot shows pipeline run details.](<../../_media/monitor_pipeline_runs2_c2949f.png>)

    You can also verify the same by using Azure Storage Explorer (https://storageexplorer.com/) to scan the files.

    ![Screenshot shows pipeline run details for the destination.](<../../_media/monitor_pipeline_runs3_22e91b.png>)

10. Create another empty text file with the new name as **file2.txt**. Upload the file2.txt file to the folder path **source/2021/07/15/07** in your storage account. You can use various tools to perform these tasks, such as [Azure Storage Explorer](https://storageexplorer.com/).

    > **Note**
    > You might be aware that a new folder path is required to be created. Please adjust the folder name with your UTC time.  For example, if the current UTC time is 7:30 AM on July. 15th, 2021, you can create the folder path as **source/2021/07/15/07/** by the rule of **{Year}/{Month}/{Day}/{Hour}/**.

11. To go back to the **Pipeline runs** view, select **All pipelines runs**, and wait for the same pipeline being triggered again automatically after another one hour.  

    ![Screenshot shows the All pipeline runs link to return to that page.](<../../_media/monitor_pipeline_runs5_219728.png>)

12. Select the new **DeltaCopyFromBlobPipeline** link for the second pipeline run when it comes, and do the same to review details. You will see the source file (file2.txt) has been copied from  **source/2021/07/15/07/**  to **destination/2021/07/15/07/** with the same file name. You can also verify the same by using Azure Storage Explorer (https://storageexplorer.com/) to scan the files in **destination** container.

## Related content

Advance to the following tutorial to learn about transforming data by using a Spark cluster on Azure:

> [!div class="nextstepaction"]
>[Transform data using Spark cluster in cloud](<../tutorial_transform_data_spark_portal/_index.md>)
