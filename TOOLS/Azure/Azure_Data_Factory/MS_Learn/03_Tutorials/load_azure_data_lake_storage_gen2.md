---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_azure_data_lake_storage_gen2"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-storage-gen2"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data into Azure Data Lake Storage Gen2 with Azure Data Factory

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-storage-gen2)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Azure Data Factory to copy data into Azure Data Lake Storage Gen2
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-storage-gen2](https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-storage-gen2); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Azure Data Lake Storage Gen2 is a set of capabilities dedicated to big data analytics, built into [Azure Blob storage](https://learn.microsoft.com/en-us/azure/data-factory/../storage/blobs/storage-blobs-introduction). It allows you to interface with your data using both file system and object storage paradigms.

Azure Data Factory (ADF) is a fully managed cloud-based data integration service. You can use the service to populate the lake with data from a rich set of on-premises and cloud-based data stores and save time when building your analytics solutions. For a detailed list of supported connectors, see the table of [Supported data stores](<../05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).

Azure Data Factory offers a scale-out, managed data movement solution. Due to the scale-out architecture of ADF, it can ingest data at a high throughput. For details, see [Copy activity performance](<../05_Connectors_and_Data_Movement/copy_activity_performance/_index.md>).

This article shows you how to use the Data Factory Copy Data tool to load data from _Amazon Web Services S3 service_ into _Azure Data Lake Storage Gen2_. You can follow similar steps to copy data from other types of data stores.

>**Tip**
>For copying data from Azure Data Lake Storage Gen1 into Gen2, refer to [this specific walkthrough](<load_azure_data_lake_storage_gen2_from_gen1/_index.md>).

## Prerequisites

* Azure subscription: If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.
* Azure Storage account with Data Lake Storage Gen2 enabled: If you don't have a Storage account, [create an account](https://portal.azure.com/#create/Microsoft.StorageAccount-ARM).
* AWS account with an S3 bucket that contains data: This article shows how to copy data from Amazon S3. You can use other data stores by following similar steps.

## Create a data factory

1. If you have not created your data factory yet, follow the steps in [Quickstart: Create a data factory by using the Azure portal and Azure Data Factory Studio](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal) to create one.  After creating it, browse to the data factory in the Azure portal.

   

1. Select **Open** on the **Open Azure Data Factory Studio** tile to launch the Data Integration application in a separate tab.

## Load data into Azure Data Lake Storage Gen2

1. In the home page of Azure Data Factory, select the **Ingest** tile to launch the Copy Data tool.

2. In the **Properties** page, choose **Built-in copy task** under **Task type**, and choose **Run once now** under **Task cadence or task schedule**, then select **Next**.

    ![Properties page](<../_media/copy_data_tool_properties_page_758cf5.png>)
3. In the **Source data store** page, complete the following steps:
    1. Select **+ New connection**. Select **Amazon S3** from the connector gallery, and select **Continue**.
	
    	![Source data store s3 page](<../_media/source_data_store_page_s3_0e4772.png>)
	
    1. In the **New connection (Amazon S3)** page, do the following steps:

        1. Specify the **Access Key ID** value.
        1. Specify the **Secret Access Key** value.
        1. Select **Test connection** to validate the settings, then select **Create**.
    
          ![Specify Amazon S3 account](<../_media/specify_amazon_s3_account_0ea9c1.png>)

    1. In the **Source data store** page, ensure that the newly created Amazon S3 connection is selected in the **Connection** block. 
    1. In the **File or folder** section, browse to the folder and file that you want to copy over. Select the folder/file, and then select **OK**.
    1. Specify the copy behavior by checking the **Recursively** and **Binary copy** options. Select **Next**.

    ![Screenshot that shows the source data store page.](<../_media/source_data_store_aa7857.png>)
	
4. In the **Destination data store** page, complete the following steps.
    1. Select **+ New connection**, and then select **Azure Data Lake Storage Gen2**, and select **Continue**.

        ![Destination data store page](<../_media/destination_data_storage_page_105ee8.png>)
    
    1. In the **New connection (Azure Data Lake Storage Gen2)** page, select your Data Lake Storage Gen2 capable account from the "Storage account name" drop-down list, and select **Create** to create the connection. 

        ![Specify Azure Data Lake Storage Gen2 account](<../_media/specify_azure_data_lake_storage_976e20.png>)

    1. In the **Destination data store** page, select the newly created connection in the **Connection** block. Then under **Folder path**, enter **copyfroms3** as the output folder name, and select **Next**. ADF will create the corresponding ADLS Gen2 file system and subfolders during copy if it doesn't exist.

        ![Screenshot that shows the destination data store page.](<../_media/destiantion_data_store_ec702c.png>)   
    
5. In the **Settings** page, specify **CopyFromAmazonS3ToADLS** for the **Task name** field, and select **Next** to use the default settings.

    ![Settings page](<../_media/copy_settings_6433bc.png>)

6. In the **Summary** page, review the settings, and select **Next**.

    ![Summary page](<../_media/copy_summary_e12181.png>)

7. On the **Deployment page**, select **Monitor** to monitor the pipeline (task). 
 
8. When the pipeline run completes successfully, you see a pipeline run that is triggered by a manual trigger. You can use links under the **Pipeline name** column to view activity details and to rerun the pipeline.

    ![Monitor pipeline runs](<../_media/monitor_pipeline_runs_ceb2cd.png>)

9. To see activity runs associated with the pipeline run, select the **CopyFromAmazonS3ToADLS** link under the **Pipeline name** column. For details about the copy operation, select the **Details** link (eyeglasses icon) under the **Activity name** column. You can monitor details like the volume of data copied from the source to the sink, data throughput, execution steps with corresponding duration, and used configuration.
 
    ![Monitor activity runs](<../_media/monitor_activity_runs_79d0ae.png>)
    
    ![Monitor activity run details](<../_media/monitor_activity_run_details_cd3960.png>)

10. To refresh the view, select **Refresh**. Select **All pipeline runs** at the top to go back to the "Pipeline runs" view.

11. Verify that the data is copied into your Data Lake Storage Gen2 account.

## Related content

* [Copy activity overview](<../05_Connectors_and_Data_Movement/copy_activity_overview/_index.md>)
* [Azure Data Lake Storage Gen2 connector](<../05_Connectors_and_Data_Movement/connector_azure_data_lake_storage/_index.md>)
