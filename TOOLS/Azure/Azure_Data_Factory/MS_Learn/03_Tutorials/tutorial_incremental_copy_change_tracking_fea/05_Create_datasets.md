---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_tracking_fea/05_Create_datasets"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal - Create datasets

[← Create linked services](<04_Create_linked_services.md>) · [Create a pipeline for the full copy →](<06_Create_a_pipeline_for_the_full_cop.md>) · section 5/7 of [Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to create a data factory with a pipeline that loads delta data based on change tracking information from Azure SQL Database and moves it to Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you create datasets to represent the data source and data destination, along with the place to store the `SYS_CHANGE_VERSION` values.

### Create a dataset to represent source data

1. In the Data Factory UI, on the **Author** tab, select the plus sign (**+**). Then select **Dataset**, or select the ellipsis for dataset actions.
   
   ![Screenshot that shows selections for starting the creation of a dataset.](<../../_media/new_dataset_menu_0a1620.png>)
1. Select **Azure SQL Database**, and then select **Continue**.
1. In the **Set Properties** window, take the following steps:
   1. For **Name**, enter **SourceDataset**.
   1. For **Linked service**, select **AzureSqlDatabaseLinkedService**.
   1. For **Table name**, select **dbo.data_source_table**.
   1. For **Import schema**, select the **From connection/store** option.
   1. Select **OK**.

   ![Screenshot that shows property settings for a source dataset.](<../../_media/source_dataset_properties_281341.png>)  

### Create a dataset to represent data copied to the sink data store

In the following procedure, you create a dataset to represent the data that's copied from the source data store. You created the *adftutorial* container in Azure Blob Storage as part of the prerequisites. Create the container if it doesn't exist, or set it to the name of an existing one. In this tutorial, the output file name is dynamically generated from the expression `@CONCAT('Incremental-', pipeline().RunId, '.txt')`.

1. In the Data Factory UI, on the **Author** tab, select **+**. Then select **Dataset**, or select the ellipsis for dataset actions.

   ![Screenshot that shows selections for starting the creation of a dataset.](<../../_media/new_dataset_menu_0a1620.png>)
1. Select **Azure Blob Storage**, and then select **Continue**.
1. Select the format of the data type as **DelimitedText**, and then select **Continue**.
1. In the  **Set properties** window, take the following steps:
   1. For **Name**, enter **SinkDataset**.
   1. For **Linked service**, select **AzureBlobStorageLinkedService**.
   1. For **File path**, enter **adftutorial/incchgtracking**.
   1. Select **OK**.   
1. After the dataset appears in the tree view, go to the **Connection** tab and select the **File name** text box. When the **Add dynamic content** option appears, select it.
       
   ![Screenshot that shows the option for setting a dynamic file path for a sink dataset.](<../../_media/sink_dataset_filepath_eed8e5.png>)
1. The **Pipeline expression builder** window appears. Paste `@concat('Incremental-',pipeline().RunId,'.csv')` in the text box.
1. Select **OK**.

### Create a dataset to represent change tracking data

In the following procedure, you create a dataset for storing the change tracking version. You created the `table_store_ChangeTracking_version` table as part of the prerequisites.

1. In the Data Factory UI, on the **Author** tab, select **+**, and then select **Dataset**.
1. Select **Azure SQL Database**, and then select **Continue**.
1. In the **Set Properties** window, take the following steps:
   1. For **Name**, enter **ChangeTrackingDataset**.
   1. For **Linked service**, select **AzureSqlDatabaseLinkedService**.
   1. For **Table name**, select **dbo.table_store_ChangeTracking_version**. 
   1. For **Import schema**, select the **From connection/store** option.
   1. Select **OK**.
