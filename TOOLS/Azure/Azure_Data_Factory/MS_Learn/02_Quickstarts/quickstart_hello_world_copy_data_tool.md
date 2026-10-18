---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/02_Quickstarts/quickstart_hello_world_copy_data_tool"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/02_Quickstarts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-hello-world-copy-data-tool"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Use the Copy Data tool in Azure Data Factory Studio to copy data

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-hello-world-copy-data-tool)

<!-- explainer:start -->
> **From Microsoft Learn** - Create an Azure data factory and then use the Copy Data tool to copy data from one location in Azure Blob Storage to another.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-hello-world-copy-data-tool](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-hello-world-copy-data-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> Looking for an easy way to move data? [Copy job](https://learn.microsoft.com/en-us/fabric/data-factory/what-is-copy-job) in Microsoft Fabric provides a simple, scalable way to load data without building a pipeline. [Learn how to create one](https://learn.microsoft.com/en-us/fabric/data-factory/create-copy-job).

In this quickstart, you use the Copy Data tool in Azure Data Factory Studio to create a pipeline that copies data from a source folder in Azure Blob Storage to a target folder.

## Prerequisites

### Azure subscription

If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.

### Prepare source data in Azure Blob Storage

To prepare source data by using a template:

1. Select the following button.

   [![Try your first data factory demo](<../_media/try_it_now_94a83f.png>)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FAzure%2Fazure-quickstart-templates%2Fmaster%2Fquickstarts%2Fmicrosoft.datafactory%2Fdata-factory-copy-data-tool%2Fazuredeploy.json)

1. You're directed to the configuration page to deploy the template. On this page:

   1. For **Resource group**, select **Create new** to create a resource group. You can leave all the other values with their defaults.

   1. Select **Review + create**, and then select **Create** to deploy the resources.

   ![Screenshot of the page for deploying a template for the creation of resources.](<../_media/deploy_template_466e9a.png>)

> **Note**
> The user who deploys the template needs to assign a role to a managed identity. This step requires permissions that can be granted through the Owner, User Access Administrator, or Managed Identity Operator role.

A new Blob Storage account is created in the new resource group. The moviesDB2.csv file is stored in a folder called **input** in Blob Storage.

### Create a data factory

You can use your existing data factory, or you can create a new one as described in [Quickstart: Create a data factory](<quickstart_create_data_factory.md>).

## Use the Copy Data tool to copy data

The Copy Data tool has five pages that walk you through the task of copying data. To start the tool:

1. In [Azure Data Factory Studio](https://adf.azure.com), go to your data factory.

1. Select the **Ingest** tile.

![Screenshot that shows the page for a data factory and the Ingest tile in Azure Data Factory Studio.](<../_media/get_started_page_c2ecf8.png>)

### Step 1: Select the task type

1. On the **Properties** page of the Copy Data tool, choose **Built-in copy task** under **Task type**.

1. Select **Next**.

![Screenshot that shows the Properties page of the Copy Data tool.](<../_media/copy_data_tool_properties_page_e3d414.png>)

### Step 2: Complete source configuration

1. On the **Source** page of the Copy Data tool, select **+ Create new connection** to add a connection.

1. Select the linked service type that you want to create for the source connection. (The example in this quickstart uses **Azure Blob Storage**.) Then select **Continue**.

   ![Screenshot that shows the gallery of service types in the dialog for a new connection, with Azure Blob Storage selected.](<../_media/select_blob_source_8c1171.png>)

1. In the **New connection (Azure Blob Storage)** dialog:
   1. For **Name**, specify a name for your connection.
   1. Under **Account selection method**, select **From Azure subscription**.
   1. In the **Azure subscription** list, select your Azure subscription.
   1. In the **Storage account name** list, select your storage account.
   1. Select **Test connection** and confirm that the connection is successful.
   1. Select **Create**.

   ![Screenshot that shows configuration details for an Azure Blob Storage account.](<../_media/configure_blob_storage_2c7ab2.png>)

1. Under **Source data store**:

   1. For **Connection**, select the newly created connection.
   1. In the **File or folder** section, select **Browse** to go to the **adftutorial/input** folder. Select the **moviesDB2.csv** file, and then select **OK**.
   1. Select the **Binary copy** checkbox to copy the file as is.
   1. Select **Next**.

   ![Screenshot that shows settings for a source data store.](<../_media/source_data_store_81624d.png>)

### Step 3: Complete destination configuration

1. On the **Target** page of the Copy Data tool, for **Connection**, select the **AzureBlobStorage** connection that you created.

1. In the **Folder path** section, enter **adftutorial/output**.

   ![Screenshot that shows settings for a destination data store.](<../_media/destination_data_store_4d6622.png>)

1. Leave other settings as default. Select **Next**.

### Step 4: Enter a name and description for the pipeline

1. On the **Settings** page of the Copy Data tool, specify a name for the pipeline and its description.
1. Select **Next** to use other default configurations.

   ![Screenshot that shows the Settings page of the Copy Data tool.](<../_media/settings_f219c5.png>)

### Step 5: Review settings and deploy

1. On the **Review and finish** page, review all settings.

1. Select **Next**.

The **Deployment complete** page shows whether the deployment is successful.

## Monitor the running results

After you finish copying the data, you can monitor the pipeline that you created:

1. On the **Deployment complete** page, select **Monitor**.

   ![Screenshot of the page that that shows a completed deployment.](<../_media/deployment_page_820891.png>)

1. The application switches to the **Monitor** tab, which shows the status of the pipeline. Select **Refresh** to refresh the list of pipelines. Select the link under **Pipeline name** to view activity run details or to rerun the pipeline.

   ![Screenshot that shows the button for refreshing the list of pipelines.](<../_media/refresh_pipeline_177a8d.png>)

1. On the page that shows the details of the activity run, select the **Details** link (eyeglasses icon) in the **Activity name** column for more details about the copy operation. For information about the properties, see the [overview article about the copy activity](<../05_Connectors_and_Data_Movement/copy_activity_overview/_index.md>).

## Related content

The pipeline in this sample copies data from one location to another location in Azure Blob Storage. To learn about using Data Factory in more scenarios, see the following tutorial:

- [Copy data from Azure Blob storage to a database in Azure SQL Database by using Azure Data Factory](<../03_Tutorials/tutorial_copy_data_portal/_index.md>)
