---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_azure_sql_data_warehouse/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-azure-sql-data-warehouse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data into Azure Synapse Analytics using Azure Data Factory or a Synapse pipeline - Prerequisites

[← overview](<_index.md>) · [Load data into Azure Synapse Analytics →](<02_Load_data_into_Azure_Synapse_Analy.md>) · section 1/2 of [Load data into Azure Synapse Analytics using Azure Data Factory or a Synapse pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Use Azure Data Factory or an Azure Synapse pipeline to copy data into Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-azure-sql-data-warehouse](https://learn.microsoft.com/en-us/azure/data-factory/load-azure-sql-data-warehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

* Azure subscription: If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.
* Azure Synapse Analytics: The data warehouse holds the data that's copied over from the SQL database. If you don't have an Azure Synapse Analytics, see the instructions in [Create an Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/sql-data-warehouse/load-data-from-azure-blob-storage-using-copy).
* Azure SQL Database: This tutorial copies data from the Adventure Works LT sample dataset in Azure SQL Database. You can create this sample database in SQL Database by following the instructions in [Create a sample database in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart).
* Azure storage account: Azure Storage is used as the _staging_ blob in the bulk copy operation. If you don't have an Azure storage account, see the instructions in [Create a storage account](https://learn.microsoft.com/en-us/azure/data-factory/../storage/common/storage-account-create).

## Create a data factory

1. If you have not created your data factory yet, follow the steps in [Quickstart: Create a data factory by using the Azure portal and Azure Data Factory Studio](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal) to create one.  After creating it, browse to the data factory in the Azure portal.

   

1. Select **Open** on the **Open Azure Data Factory Studio** tile to launch the Data Integration application in a separate tab.
