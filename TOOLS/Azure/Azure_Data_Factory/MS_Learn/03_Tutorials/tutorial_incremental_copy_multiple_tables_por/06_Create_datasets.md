---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_multiple_tables_por/06_Create_datasets"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from multiple tables in SQL Server to a database in Azure SQL Database using the Azure portal - Create datasets

[← Create linked services](<05_Create_linked_services.md>) · [Create a pipeline →](<07_Create_a_pipeline.md>) · section 6/11 of [Incrementally load data from multiple tables in SQL Server to a database in Azure SQL Database using the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - In this tutorial, you create an Azure data factory with a pipeline that loads delta data from multiple tables in a SQL Server database to a database in Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-multiple-tables-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create datasets to represent the data source, the data destination, and the place to store the watermark.

### Create a source dataset

1. In the left pane, click **+ (plus)**, and click **Dataset**.

1. In the **New Dataset** window, select **SQL Server**, click **Continue**. 

1. You see a new tab opened in the Web browser for configuring the dataset. You also see a dataset in the tree view. In the **General** tab of the Properties window at the bottom, enter **SourceDataset** for **Name**. 

1. Switch to the **Connection** tab in the Properties window, and select **SqlServerLinkedService** for **Linked service**. You do not select a table here. The Copy activity in the pipeline uses a SQL query to load the data rather than load the entire table.

   ![Source dataset - connection](<../../_media/source_dataset_connection_71aae9.png>)

### Create a sink dataset
1. In the left pane, click **+ (plus)**, and click **Dataset**.

1. In the **New Dataset** window, select **Azure SQL Database**, and click **Continue**. 

1. You see a new tab opened in the Web browser for configuring the dataset. You also see a dataset in the tree view. In the **General** tab of the Properties window at the bottom, enter **SinkDataset** for **Name**.

1. Switch to the **Parameters** tab in the Properties window, and do the following steps: 

    1. Click **New** in the **Create/update parameters** section. 
    1. Enter **SinkTableName** for the **name**, and **String** for the **type**. This dataset takes **SinkTableName** as a parameter. The SinkTableName parameter is set by the pipeline dynamically at runtime. The ForEach activity in the pipeline iterates through a list of table names and passes the table name to this dataset in each iteration.
   
        ![Sink Dataset - properties](<../../_media/sink_dataset_parameters_2debfe.png>)
1. Switch to the **Connection** tab in the Properties window, and select **AzureSqlDatabaseLinkedService** for **Linked service**. For **Table** property, click **Add dynamic content**.   
	
1. In the **Add Dynamic Content** window, select **SinkTableName** in the **Parameters** section. 
 
1. After clicking **Finish**, you see "@dataset().SinkTableName" as the table name.

   ![Sink Dataset - connection](<../../_media/sink_dataset_connection_completion_c5f746.png>)

### Create a dataset for a watermark
In this step, you create a dataset for storing a high watermark value. 

1. In the left pane, click **+ (plus)**, and click **Dataset**.

1. In the **New Dataset** window, select **Azure SQL Database**, and click **Continue**. 

1. In the **General** tab of the Properties window at the bottom, enter **WatermarkDataset** for **Name**.
1. Switch to the **Connection** tab, and do the following steps: 

    1. Select **AzureSqlDatabaseLinkedService** for **Linked service**.
    1. Select **[dbo].[watermarktable]** for **Table**.

        ![Watermark Dataset - connection](<../../_media/watermark_dataset_connection_8ba1d1.png>)
