---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_copy_data_portal_private/04_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data securely from Azure Blob storage to a SQL database by using private endpoints - Create a pipeline

[← Create an Azure integration runtime in Data Factory Managed Virtual Network](<03_Create_an_Azure_integration_runtim.md>) · [overview ↑](<_index.md>) · section 4/4 of [Copy data securely from Azure Blob storage to a SQL database by using private endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - This tutorial provides step-by-step instructions for using the Azure portal to create a data factory with a pipeline. The pipeline uses the copy activity to copy data from Azure Blob storage to an Azure SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a pipeline with a copy activity in the data factory. The copy activity copies data from Blob storage to SQL Database. In the [Quickstart tutorial](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal), you created a pipeline by following these steps:

1. Create the linked service.
1. Create input and output datasets.
1. Create a pipeline.

In this tutorial, you start by creating a pipeline. Then you create linked services and datasets when you need them to configure the pipeline.

1. On the home page, select **Orchestrate**.

   ![Screenshot that shows the data factory home page with the Orchestrate button highlighted.](<../../_media/orchestrate_93a646.png>)

1. In the properties pane for the pipeline, enter **CopyPipeline** for the pipeline name.

1. In the **Activities** tool box, expand the **Move and Transform** category, and drag the **Copy data** activity from the tool box to the pipeline designer surface. Enter **CopyFromBlobToSql** for the name.

    ![Screenshot that shows the copy activity.](<../../_media/drag_drop_copy_activity_9c74da.png>)

### Configure a source

>**Tip**
>In this tutorial, you use **Account key** as the authentication type for your source data store. You can also choose other supported authentication methods, such as **SAS URI**,**Service Principal**, and **Managed Identity** if needed. For more information, see the corresponding sections in [Copy and transform data in Azure Blob storage by using Azure Data Factory](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/03_Linked_service_properties.md#linked-service-properties>).
>
>To store secrets for data stores securely, we also recommend that you use Azure Key Vault. For more information and illustrations, see [Store credentials in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>).

#### Create a source dataset and linked service

1. Go to the **Source** tab. Select **+ New** to create a source dataset.

1. In the **New Dataset** dialog box, select **Azure Blob Storage**, and then select **Continue**. The source data is in Blob storage, so you select **Azure Blob Storage** for the source dataset.

1. In the **Select Format** dialog box, select the format type of your data, and then select **Continue**.

1. In the **Set Properties** dialog box, enter **SourceBlobDataset** for **Name**. Select the check box for **First row as header**. Under the **Linked service** text box, select **+ New**.

1. In the **New linked service (Azure Blob Storage)** dialog box, enter **AzureStorageLinkedService** as **Name**, and select your storage account from the **Storage account name** list. 

1. Make sure you enable **Interactive authoring**. It might take around one minute to be enabled.

    ![Screenshot that shows Interactive authoring.](<../../_media/interactive_authoring_c4ef90.png>)

1. Select **Test connection**. It should fail when the storage account allows access only from **Selected networks** and requires Data Factory to create a private endpoint to it that should be approved prior to using it. In the error message, you should see a link to create a private endpoint that you can follow to create a managed private endpoint. An alternative is to go directly to the **Manage** tab and follow instructions in the [next section](#create-a-managed-private-endpoint) to create a managed private endpoint.

   > **Note**
   > The **Manage** tab might not be available for all data factory instances. If you don't see it, you can access private endpoints by selecting **Author** > **Connections** > **Private Endpoint**.
1. Keep the dialog box open, and then go to your storage account.

1. Follow instructions in [this section](#approval-of-a-private-link-in-a-storage-account) to approve the private link.

1. Go back to the dialog box. Select **Test connection** again, and select **Create** to deploy the linked service.

1. After the linked service is created, it goes back to the **Set properties** page. Next to **File path**, select **Browse**.

1. Go to the **adftutorial/input** folder, select the **emp.txt** file, and then select **OK**.

1. Select **OK**. It automatically goes to the pipeline page. On the **Source** tab, confirm that **SourceBlobDataset** is selected. To preview data on this page, select **Preview data**.

    ![Screenshot that shows the source dataset.](<../../_media/source_dataset_selected_801bae.png>)

#### Create a managed private endpoint

If you didn't select the hyperlink when you tested the connection, follow the path. Now you need to create a managed private endpoint that you'll connect to the linked service you created.

1. Go to the **Manage** tab.

   > **Note**
   > The **Manage** tab might not be available for all Data Factory instances. If you don't see it, you can access private endpoints by selecting **Author** > **Connections** > **Private Endpoint**.

1. Go to the **Managed private endpoints** section.

1. Select **+ New** under **Managed private endpoints**.

    ![Screenshot that shows the Managed private endpoints New button.](<../../_media/new_managed_private_endpoint_94eee8.png>) 

1. Select the **Azure Blob Storage** tile from the list, and select **Continue**.

1. Enter the name of the storage account you created.

1. Select **Create**.

1. After a few seconds, you should see that the private link created needs an approval.

1. Select the private endpoint that you created. You can see a hyperlink that will lead you to approve the private endpoint at the storage account level.

    ![Screenshot that shows the Managed private endpoint pane.](<../../_media/manage_private_endpoint_925949.png>) 

#### Approval of a private link in a storage account
1. In the storage account, go to **Private endpoint connections** under the **Settings** section.

1. Select the check box for the private endpoint you created, and select **Approve**.

    ![Screenshot that shows the Approve button for the private endpoint.](<../../_media/approve_private_endpoint_d40bc5.png>)

1. Add a description, and select **yes**.
1. Go back to the **Managed private endpoints** section of the **Manage** tab in Data Factory.
1. After about one or two minutes, you should see the approval of your private endpoint appear in the Data Factory UI.

### Configure a sink
>**Tip**
>In this tutorial, you use **SQL authentication** as the authentication type for your sink data store. You can also choose other supported authentication methods, such as **Service Principal** and **Managed Identity** if needed. For more information, see corresponding sections in [Copy and transform data in Azure SQL Database by using Azure Data Factory](<../../05_Connectors_and_Data_Movement/connector_azure_sql_database/03_Linked_service_properties.md#linked-service-properties>).
>
>To store secrets for data stores securely, we also recommend that you use Azure Key Vault. For more information and illustrations, see [Store credentials in Azure Key Vault](<../../12_Security/store_credentials_in_key_vault.md>).

#### Create a sink dataset and linked service
1. Go to the **Sink** tab, and select **+ New** to create a sink dataset.

1. In the **New Dataset** dialog box, enter **SQL** in the search box to filter the connectors. Select **Azure SQL Database**, and then select **Continue**. In this tutorial, you copy data to a SQL database.

1. In the **Set Properties** dialog box, enter **OutputSqlDataset** for **Name**. From the **Linked service** drop-down list, select **+ New**. A dataset must be associated with a linked service. The linked service has the connection string that Data Factory uses to connect to the SQL database at runtime. The dataset specifies the container, folder, and the file (optional) to which the data is copied.

1. In the **New linked service (Azure SQL Database)** dialog box, take the following steps:

    1. Under **Name**, enter **AzureSqlDatabaseLinkedService**.
    1. Under **Server name**, select your SQL Server instance.
    1. Make sure you enable **Interactive authoring**.
    1. Under **Database name**, select your SQL database.
    1. Under **User name**, enter the name of the user.
    1. Under **Password**, enter the password for the user.
    1. Select **Test connection**. It should fail because the SQL server allows access only from **Selected networks** and requires Data Factory to create a private endpoint to it, which should be approved prior to using it. In the error message, you should see a link to create a private endpoint that you can follow to create a managed private endpoint. An alternative is to go directly to the **Manage** tab and follow instructions in the next section to create a managed private endpoint.
    1. Keep the dialog box open, and then go to your selected SQL server.
    1. Follow instructions in [this section](#approval-of-a-private-link-in-sql-server) to approve the private link.
    1. Go back to the dialog box. Select **Test connection** again, and select **Create** to deploy the linked service.

1. It automatically goes to the **Set Properties** dialog box. In **Table**, select **[dbo].[emp]**. Then select **OK**.

1. Go to the tab with the pipeline, and in **Sink dataset**, confirm that **OutputSqlDataset** is selected.

    ![Screenshot that shows the Pipeline tab.](<../../_media/pipeline_tab_2_5d4596.png>)

You can optionally map the schema of the source to the corresponding schema of the destination by following [Schema mapping in copy activity](<../../05_Connectors_and_Data_Movement/copy_activity_schema_and_type_mapping/_index.md>).

#### Create a managed private endpoint

If you didn't select the hyperlink when you tested the connection, follow the path. Now you need to create a managed private endpoint that you'll connect to the linked service you created.

1. Go to the **Manage** tab.
1. Go to the **Managed private endpoints** section.
1. Select **+ New** under **Managed private endpoints**.

    ![Screenshot that shows the Managed private endpoints New button.](<../../_media/new_managed_private_endpoint_94eee8.png>) 

1. Select the **Azure SQL Database** tile from the list, and select **Continue**.
1. Enter the name of the SQL server you selected.
1. Select **Create**.
1. After a few seconds, you should see that the private link created needs an approval.
1. Select the private endpoint that you created. You can see a hyperlink that will lead you to approve the private endpoint at the SQL server level.

#### Approval of a private link in SQL Server
1. In the SQL server, go to **Private endpoint connections** under the **Settings** section.
1. Select the check box for the private endpoint you created, and select **Approve**.
1. Add a description, and select **yes**.
1. Go back to the **Managed private endpoints** section of the **Manage** tab in Data Factory.
1. It should take one or two minutes for the approval to appear for your private endpoint.

#### Debug and publish the pipeline

You can debug a pipeline before you publish artifacts (linked services, datasets, and pipeline) to Data Factory or your own Azure Repos Git repository.

1. To debug the pipeline, select **Debug** on the toolbar. You see the status of the pipeline run in the **Output** tab at the bottom of the window.
1. After the pipeline can run successfully, in the top toolbar, select **Publish all**. This action publishes entities (datasets and pipelines) you created to Data Factory.
1. Wait until you see the **Successfully published** message. To see notification messages, select **Show Notifications** in the upper-right corner (bell button).

#### Summary
The pipeline in this sample copies data from Blob storage to SQL Database by using private endpoints in Data Factory Managed Virtual Network. You learned how to:

* Create a data factory.
* Create a pipeline with a copy activity.
