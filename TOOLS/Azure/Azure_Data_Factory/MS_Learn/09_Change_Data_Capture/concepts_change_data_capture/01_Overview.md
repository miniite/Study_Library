---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/09_Change_Data_Capture/concepts_change_data_capture/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/09_Change_Data_Capture"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-change-data-capture"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture in Azure Data Factory and Azure Synapse Analytics - Overview

[← overview](<_index.md>) · [Best Practices →](<02_Best_Practices.md>) · section 1/3 of [Change data capture in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about change data capture in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-change-data-capture](https://learn.microsoft.com/en-us/azure/data-factory/concepts-change-data-capture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you perform data integration and ETL processes in the cloud, your jobs can perform better and be more effective when you only read the source data that changed since the last time the pipeline ran, rather than always querying an entire dataset on each run. ADF provides multiple different ways for you to easily get delta data only from the last run.

### Change Data Capture factory resource

The easiest and quickest way to get started in data factory with CDC is through the factory level Change Data Capture resource. From the main pipeline designer, select **New** under Factory Resources to create a new Change Data Capture. The CDC factory resource provides a configuration walk-through experience where you can select your sources and destinations, apply optional transformations, and then select start to begin your data capture. With the CDC resource, you don't need to design pipelines or data flow activities. You're also only billed for four cores of General Purpose data flows while your data in being processed. You can set a preferred latency, which ADF uses to wake up and look for changed data. That initial check is the only time you are billed. The top-level CDC resource is also the ADF method of running your processes continuously. Pipelines in ADF are batch only, but the CDC resource can run continuously.

### Native change data capture in mapping data flow

ADF mapping data flow can automatically detect and extract changed data, including inserted, updated, and deleted rows from the source databases. No timestamp or ID columns are required to identify the changes since it uses the native change data capture technology in the databases. By chaining a source transform and a sink transform reference to a database dataset in a mapping data flow, you can see the changes happened on the source database to be automatically applied to the target database, so that you can easily synchronize data between two tables. You can also add any transformations in between for any business logic to process the delta data. When defining your sink data destination, you can set insert, update, upsert, and delete operations in your sink without the need of an Alter Row transformation because ADF is able to automatically detect the row makers.

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=ba3e201c-c9d0-4c1d-806c-b3c8ca601de2]

**Supported connectors**
-   [SAP CDC](<../../05_Connectors_and_Data_Movement/connector_sap_change_data_capture/_index.md>)
-   [Azure SQL Database](<../../05_Connectors_and_Data_Movement/connector_azure_sql_database/_index.md>)
-   [SQL Server](<../../05_Connectors_and_Data_Movement/connector_sql_server/_index.md>)
-   [Azure SQL Managed Instance](<../../05_Connectors_and_Data_Movement/connector_azure_sql_managed_instance/_index.md>)
-   [Azure Cosmos DB (SQL API)](<../../05_Connectors_and_Data_Movement/connector_azure_cosmos_db/_index.md>)
-   [Azure Cosmos DB analytical store](https://learn.microsoft.com/en-us/azure/cosmos-db/analytical-store-introduction)
-   [Snowflake](<../../05_Connectors_and_Data_Movement/connector_snowflake/_index.md>)

### Auto incremental extraction in mapping data flow

The newly updated rows or updated files can be automatically detected and extracted by ADF mapping data flow from the source stores. When you want to get delta data from the databases, the incremental column is required to identify the changes. When you want to load new files or updated files only from a storage store, ADF mapping data flow just works through files’ last modify time.

**Supported connectors**
-   [Azure Blob Storage](<../../05_Connectors_and_Data_Movement/connector_azure_blob_storage/_index.md>)
-   [ADLS Gen2](<../../03_Tutorials/load_azure_data_lake_storage_gen2.md>)
-   [ADLS Gen1](https://learn.microsoft.com/en-us/azure/data-factory/load-azure-data-lake-store)
-   [Azure SQL Database](<../../05_Connectors_and_Data_Movement/connector_azure_sql_database/_index.md>)
-   [SQL Server](<../../05_Connectors_and_Data_Movement/connector_sql_server/_index.md>)
-   [Azure SQL Managed Instance](<../../05_Connectors_and_Data_Movement/connector_azure_sql_managed_instance/_index.md>)
-   [Azure Database for MySQL](<../../05_Connectors_and_Data_Movement/connector_azure_database_for_mysql/_index.md>)
-   [Azure Database for PostgreSQL](<../../05_Connectors_and_Data_Movement/connector_azure_database_for_postgresql/_index.md>)
-   [Common data model](<../../05_Connectors_and_Data_Movement/format_common_data_model.md>)

### Customer managed delta data extraction in pipeline

You can always build your own delta data extraction pipeline for all ADF supported data stores including using lookup activity to get the watermark value stored in an external control table, copy activity, or mapping data flow activity to query the delta data against timestamp or ID column, and SP activity to write the new watermark value back to your external control table for the next run.  When you want to load new files only from a storage store, you can either delete files every time after they have been moved to the destination successfully, or use the time partitioned folder or file names or last modified time to identify the new files.
