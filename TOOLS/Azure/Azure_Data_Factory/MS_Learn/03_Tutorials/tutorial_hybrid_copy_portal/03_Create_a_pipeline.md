---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_hybrid_copy_portal/03_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from a SQL Server database to Azure Blob storage - Create a pipeline

[← Create a data factory](<02_Create_a_data_factory.md>) · [overview ↑](<_index.md>) · section 3/3 of [Copy data from a SQL Server database to Azure Blob storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to copy data from an on-premises data store to the cloud by using a self-hosted integration runtime in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. On the Azure Data Factory home page, select **Orchestrate**. A pipeline is automatically created for you. You see the pipeline in the tree view, and its editor opens.

   ![Screenshot that shows the data factory home page with the Orchestrate button highlighted.](<../../_media/orchestrate_93a646.png>)

1. In the General panel under **Properties**, specify **SQLServerToBlobPipeline** for **Name**. Then collapse the panel by clicking the Properties icon in the top-right corner.

1. In the **Activities** tool box, expand **Move & Transform**. Drag and drop the **Copy** activity to the pipeline design surface. Set the name of the activity to **CopySqlServerToAzureBlobActivity**.

1. In the **Properties** window, go to the **Source** tab, and select **+ New**.

1. In the **New Dataset** dialog box, search for **SQL Server**. Select **SQL Server**, and then select **Continue**.
    ![New SqlServer dataset](<../../_media/create_sqlserver_dataset_2c1c20.png>)

1. In the **Set Properties** dialog box, under **Name**, enter **SqlServerDataset**. Under **Linked service**, select **+ New**. You create a connection to the source data store (SQL Server database) in this step.

1. In the **New Linked Service** dialog box, add **Name** as **SqlServerLinkedService**. Under **Connect via integration runtime**, select **+New**.  In this section, you create a self-hosted integration runtime and associate it with an on-premises machine with the SQL Server database. The self-hosted integration runtime is the component that copies data from the SQL Server database on your machine to Blob storage.

1. In the **Integration Runtime Setup** dialog box, select **Self-Hosted**, and then select **Continue**.

1. Under name, enter **TutorialIntegrationRuntime**. Then select **Create**.

1. For Settings, select **Click here to launch the express setup for this computer**. This action installs the integration runtime on your machine and registers it with Data Factory. Alternatively, you can use the manual setup option to download the installation file, run it, and use the key to register the integration runtime.
    ![Integration runtime setup](<../../_media/intergration_runtime_setup_8649de.png>)

1. In the **Integration Runtime (Self-hosted) Express Setup** window, select **Close** when the process is finished.

    ![Integration runtime (self-hosted) express setup](<../../_media/integration_runtime_setup_successful_a1df56.png>)

1. In the **New linked service (SQL Server)** dialog box, confirm that **TutorialIntegrationRuntime** is selected under **Connect via integration runtime**. Then, take the following steps:

    a. Under **Name**, enter **SqlServerLinkedService**.

    b. Under **Server name**, enter the name of your SQL Server instance.

    c. Under **Database name**, enter the name of the database with the **emp** table.

    d. Under **Authentication type**, select the appropriate authentication type that Data Factory should use to connect to your SQL Server database.

    e. Under **User name** and **Password**, enter the user name and password. Use *mydomain\\myuser* as user name if needed.

    f. Select **Test connection**. This step is to confirm that Data Factory can connect to your SQL Server database by using the self-hosted integration runtime you created.

    g. To save the linked service, select **Create**.
 
    ![New linked service (SQL Server)](<../../_media/new_sqlserver_linked_service_b2b017.png>)

1. After the linked service is created, you're back to the **Set properties** page for the SqlServerDataset. Take the following steps:

    a. In **Linked service**, confirm that you see **SqlServerLinkedService**.

    b. Under **Table name**, select **[dbo].[emp]**.
    
    c. Select **OK**.

1. Go to the tab with **SQLServerToBlobPipeline**, or select **SQLServerToBlobPipeline** in the tree view.

1. Go to the **Sink** tab at the bottom of the **Properties** window, and select **+ New**.

1. In the **New Dataset** dialog box, select **Azure Blob Storage**. Then select **Continue**.

1. In **Select Format** dialog box, choose the format type of your data. Then select **Continue**.

    ![Data format selection](<../../_media/select_data_format_50e413.png>)

1. In the **Set Properties** dialog box, enter **AzureBlobDataset** for Name. Next to the **Linked service** text box, select **+ New**.

1. In the **New Linked Service (Azure Blob Storage)** dialog box, enter **AzureStorageLinkedService** as name, select your storage account from the **Storage account** name list. Test connection, and then select **Create** to deploy the linked service.

1. After the linked service is created, you're back to the **Set properties** page. Select **OK**.

1. Open the sink dataset. On the **Connection** tab, take the following steps:

    a. In **Linked service**, confirm that **AzureStorageLinkedService** is selected.

    b. In **File path**, enter **adftutorial/fromonprem** for the **Container/ Directory** part. If the output folder doesn't exist in the adftutorial container, Data Factory automatically creates the output folder.

    c. For the **File** part, select **Add dynamic content**.
    ![dynamic expression for resolving file name](<../../_media/file_name_876d17.png>)

    d. Add `@CONCAT(pipeline().RunId, '.txt')`, and then select **Finish**. This action will rename the file with PipelineRunID.txt.

1. Go to the tab with the pipeline opened, or select the pipeline in the tree view. In **Sink Dataset**, confirm that **AzureBlobDataset** is selected.

1. To validate the pipeline settings, select **Validate** on the toolbar for the pipeline. To close the **Pipe validation output**, select the **>>** icon.
    ![validate pipeline](<../../_media/validate_pipeline_21a7c5.png>)
    

1. To publish entities you created to Data Factory, select **Publish all**.

1. Wait until you see the **Publishing completed** pop-up. To check the status of publishing, select the **Show notifications** link on the top of the window. To close the notification window, select **Close**.

## Trigger a pipeline run

Select **Add Trigger** on the toolbar for the pipeline, and then select **Trigger Now**.

## Monitor the pipeline run

1. Go to the **Monitor** tab. You see the pipeline that you manually triggered in the previous step.

1. To view activity runs associated with the pipeline run, select the **SQLServerToBlobPipeline** link under *PIPELINE NAME*. 
    ![Monitor pipeline runs](<../../_media/pipeline_runs_df6897.png>)

1. On the **Activity runs** page, select the Details (eyeglasses image) link to see details about the copy operation. To go back to the Pipeline Runs view, select **All pipeline runs** at the top.

## Verify the output

The pipeline automatically creates the output folder named *fromonprem* in the `adftutorial` blob container. Confirm that you see the *[pipeline().RunId].txt* file in the output folder.

## Related content

The pipeline in this sample copies data from one location to another in Blob storage. You learned how to:

> [!div class="checklist"]
> * Create a data factory.
> * Create a self-hosted integration runtime.
> * Create SQL Server and Storage linked services.
> * Create SQL Server and Blob storage datasets.
> * Create a pipeline with a copy activity to move the data.
> * Start a pipeline run.
> * Monitor the pipeline run.

For a list of data stores that are supported by Data Factory, see [Supported data stores](<../../05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).

To learn how to copy data in bulk from a source to a destination, advance to the following tutorial:

> [!div class="nextstepaction"]
>[Copy data in bulk](<../tutorial_bulk_copy_portal/_index.md>)
