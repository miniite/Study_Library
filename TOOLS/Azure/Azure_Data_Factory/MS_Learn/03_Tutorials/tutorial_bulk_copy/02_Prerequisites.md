---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_bulk_copy/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables in bulk by using Azure Data Factory using PowerShell - Prerequisites

[← End-to-end workflow](<01_End_to_end_workflow.md>) · [Create a data factory →](<03_Create_a_data_factory.md>) · section 2/7 of [Copy multiple tables in bulk by using Azure Data Factory using PowerShell](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Use Azure Data Factory with Copy Activity to copy data from a source data store to a destination data store in bulk.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

* **Azure PowerShell**. Follow the instructions in [How to install and configure Azure PowerShell](https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell).
* **Azure Storage account**. The Azure Storage account is used as staging blob storage in the bulk copy operation. 
* **Azure SQL Database**. This database contains the source data. 
* **Azure Synapse Analytics**. This data warehouse holds the data copied over from the SQL Database. 

### Prepare SQL Database and Azure Synapse Analytics

**Prepare the source Azure SQL Database**:

Create a database with the Adventure Works LT sample data in SQL Database by following [Create a database in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart) article. This tutorial copies all the tables from this sample database to Azure Synapse Analytics.

**Prepare the sink Azure Synapse Analytics**:

1. If you don't have an Azure Synapse Analytics workspace, see the [Get started with Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/get-started) article for steps to create one.

2. Create corresponding table schemas in Azure Synapse Analytics. You use Azure Data Factory to migrate/copy data in a later step.

## Azure services to access SQL server

For both SQL Database and Azure Synapse Analytics, allow Azure services to access SQL server. Ensure that **Allow access to Azure services** setting is turned **ON** for your server. This setting allows the Data Factory service to read data from your Azure SQL Database and write data to Azure Synapse Analytics. To verify and turn on this setting, do the following steps:

1. Click **All services** on the left and click **SQL servers**.
2. Select your server, and click **Firewall** under **SETTINGS**.
3. In the **Firewall settings** page, click **ON** for **Allow access to Azure services**.
