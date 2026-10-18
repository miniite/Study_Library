---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_tracking_fea/01_High_level_solution"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal - High-level solution

[← overview](<_index.md>) · [Create a data source table in Azure SQL Database →](<02_Create_a_data_source_table_in_Azur.md>) · section 1/7 of [Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn how to create a data factory with a pipeline that loads delta data based on change tracking information from Azure SQL Database and moves it to Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you create two pipelines that perform the following operations.

> **Note**
> This tutorial uses Azure SQL Database as the source data store. You can also use SQL Server.

1. **Initial loading of historical data**: You create a pipeline with a copy activity that copies the entire data from the source data store (Azure SQL Database) to the destination data store (Azure Blob Storage):
    1. Enable change tracking technology in the source database in Azure SQL Database.
    2. Get the initial value of `SYS_CHANGE_VERSION` in the database as the baseline to capture changed data.
    3. Load full data from the source database into Azure Blob Storage.

    ![Diagram that shows full loading of data.](<../../_media/full_load_flow_diagram_1a522f.png>)
1.  **Incremental loading of delta data on a schedule**: You create a pipeline with the following activities and run it periodically:
    1. Create *two lookup activities* to get the old and new `SYS_CHANGE_VERSION` values from Azure SQL Database.
    2. Create *one copy activity* to copy the inserted, updated, or deleted data (the delta data) between the two `SYS_CHANGE_VERSION` values from Azure SQL Database to Azure Blob Storage.

       You load the delta data by joining the primary keys of changed rows (between two `SYS_CHANGE_VERSION` values) from `sys.change_tracking_tables` with data in the source table, and then move the delta data to the destination.
    3. Create *one stored procedure activity* to update the value of `SYS_CHANGE_VERSION` for the next pipeline run. 

    ![Diagram that shows incremental loading of data.](<../../_media/incremental_load_flow_diagram_cd9ffe.png>)

## Prerequisites

* **Azure subscription**. If you don't have one, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.
* **Azure SQL Database**. You use a database in Azure SQL Database as the *source* data store. If you don't have one, see [Create a database in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart) for steps to create it.
* **Azure storage account**. You use Blob Storage as the *sink* data store. If you don't have an Azure storage account, see [Create a storage account](https://learn.microsoft.com/en-us/azure/data-factory/../storage/common/storage-account-create) for steps to create one. Create a container named *adftutorial*.
