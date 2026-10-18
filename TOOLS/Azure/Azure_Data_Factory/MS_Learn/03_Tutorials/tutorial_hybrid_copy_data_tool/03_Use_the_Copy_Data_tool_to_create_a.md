---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_hybrid_copy_data_tool/03_Use_the_Copy_Data_tool_to_create_a"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-data-tool"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from a SQL Server database to Azure Blob storage by using the Copy Data tool - Use the Copy Data tool to create a pipeline

[← Create a data factory](<02_Create_a_data_factory.md>) · [overview ↑](<_index.md>) · section 3/3 of [Copy data from a SQL Server database to Azure Blob storage by using the Copy Data tool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Create an Azure Data Factory and then use the Copy Data tool to copy data from a SQL Server database to Azure Blob storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-data-tool](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-data-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. On the Azure Data Factory home page, select **Ingest** to launch the Copy Data tool.

   ![Screenshot that shows the Azure Data Factory home page.](<../../_media/get_started_page_c2ecf8.png>)

1. On the **Properties** page of the Copy Data tool, choose **Built-in copy task** under **Task type**, and choose **Run once now** under **Task cadence or task schedule**, then select **Next**.

1. On the **Source data store** page, select on **+ Create new connection**.

1. Under **New connection**, search for **SQL Server**, and then select **Continue**.

1. In the **New connection (SQL server)** dialog box, under **Name**, enter **SqlServerLinkedService**. Select **+New** under **Connect via integration runtime**. You must create a self-hosted integration runtime, download it to your machine, and register it with Data Factory. The self-hosted integration runtime copies data between your on-premises environment and the cloud.

1. In the **Integration runtime setup** dialog box, select **Self-Hosted**. Then select **Continue**.

   ![Create integration runtime](<../../_media/create_self_hosted_integration_runtime_e8ee5b.png>)

1. In the **Integration runtime setup** dialog box, under **Name**, enter **TutorialIntegrationRuntime**. Then select **Create**.

1. In the **Integration runtime setup** dialog box, select **Click here to launch the express setup for this computer**. This action installs the integration runtime on your machine and registers it with Data Factory. Alternatively, you can use the manual setup option to download the installation file, run it, and use the key to register the integration runtime.

1. Run the downloaded application. You see the status of the express setup in the window.

    ![Express setup status](<../../_media/express_setup_status_7111ff.png>)

1. In the **New Connection (SQL Server)** dialog box, confirm that **TutorialIntegrationRuntime** is selected under **Connect via integration runtime**. Then, take the following steps:

    a. Under **Name**, enter **SqlServerLinkedService**.

    b. Under **Server name**, enter the name of your SQL Server instance.

    c. Under **Database name**, enter the name of your on-premises database.

    d. Under **Authentication type**, select appropriate authentication.

    e. Under **User name**, enter the name of user with access to SQL Server.

    f. Enter the **Password** for the user.

    g. Test connection and select **Create**.

      ![Integration runtime selected](<../../_media/integration_runtime_selected_252f54.png>)

1. On the **Source data store** page, ensure that the newly created **SQL Server** connection is selected in the **Connection** block. Then in the **Source tables** section, choose **EXISTING TABLES** and select the **dbo.emp** table in the list, and select **Next**. You can select any other table based on your database.

1. On the **Apply filter** page, you can preview data and view the schema of the input data by selecting the **Preview data** button. Then select **Next**.

1. On the **Destination data store** page, select **+ Create new connection**

1. In **New connection**, search and select **Azure Blob Storage**, and then select **Continue**.

   ![Blob storage selection](<../../_media/select_destination_data_store_04db0b.png>)

1. On the **New connection (Azure Blob Storage)** dialog, take the following steps:

   a. Under **Name**, enter **AzureStorageLinkedService**.

   b. Under **Connect via integration runtime**, select **TutorialIntegrationRuntime**, and select **Account key** under **Authentication method**.
   
   c. Under **Azure subscription**, select your Azure subscription from the drop-down list.

   d. Under **Storage account name**, select your storage account from the drop-down list.

   e. Test connection and select **Create**.

1. In the **Destination data store** dialog, make sure that the newly created **Azure Blob Storage** connection is selected in the **Connection** block. Then under **Folder path**, enter **adftutorial/fromonprem**. You created the **adftutorial** container as part of the prerequisites. If the output folder doesn't exist (in this case **fromonprem**), Data Factory automatically creates it. You can also use the **Browse** button to browse the blob storage and its containers/folders. If you do not specify any value under **File name**, by default the name from the source would be used (in this case **dbo.emp**).

   ![Screenshot that shows the configuration of the 'Destination data store' page.](<../../_media/destination_data_store_1fb95d.png>)

1. On the **File format settings** dialog, select **Next**.

1. On the **Settings** dialog, under **Task name**, enter **CopyFromOnPremSqlToAzureBlobPipeline**, and then select **Next**. The Copy Data tool creates a pipeline with the name you specify for this field.

1. On the **Summary** dialog, review values for all the settings, and select **Next**.

1. On the **Deployment** page, select **Monitor** to monitor the pipeline (task). 

1. When the pipeline run completes, you can view the status of the pipeline you created. 

1. On the "Pipeline runs" page, select **Refresh** to refresh the list. Select the link under **Pipeline name** to view activity run details or rerun the pipeline. 

    ![Screenshot that shows the 'Pipeline runs' page.](<../../_media/pipeline_runs_64b248.png>)

1. On the "Activity runs" page, select the **Details** link (eyeglasses icon) under the **Activity name** column for more details about copy operation. To go back to the "Pipeline runs" page, select the **All pipeline runs** link in the breadcrumb menu. To refresh the view, select **Refresh**.

    ![Screenshot that shows the activity details.](<../../_media/activity_details_dad0a6.png>)

1. Confirm that you see the output file in the **fromonprem** folder of the **adftutorial** container.

1. Select the **Author** tab on the left to switch to the editor mode. You can update the linked services, datasets, and pipelines created by the tool by using the editor. Select **Code** to view the JSON code associated with the entity opened in the editor. For details on how to edit these entities in the Data Factory UI, see [the Azure portal version of this tutorial](<../tutorial_copy_data_portal/_index.md>).

    ![Screenshot that shows the Author tab.](<../../_media/author_tab_9e48dc.png>)

## Related content

The pipeline in this sample copies data from a SQL Server database to Blob storage. You learned how to:

> [!div class="checklist"]
> * Create a data factory.
> * Use the Copy Data tool to create a pipeline.
> * Monitor the pipeline and activity runs.

For a list of data stores that are supported by Data Factory, see [Supported data stores](<../../05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).

To learn about how to copy data in bulk from a source to a destination, advance to the following tutorial:

> [!div class="nextstepaction"]
>[Copy data in bulk](<../tutorial_bulk_copy_portal/_index.md>)
