---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_overview/06_Auto_create_sink_tables"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy activity in Azure Data Factory and Azure Synapse Analytics - Auto create sink tables

[← Add additional columns during copy](<05_Add_additional_columns_during_copy.md>) · [overview ↑](<_index.md>) · section 6/6 of [Copy activity in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about the Copy activity in Azure Data Factory and Azure Synapse Analytics. You can use it to copy data from a supported source data store to a supported sink data store.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-overview](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you copy data into SQL database/Azure Synapse Analytics, if the destination table doesn't exist, copy activity supports automatically creating it based on the source data. It aims to help you quickly get started to load the data and evaluate SQL database/Azure Synapse Analytics. After the data ingestion, you can review and adjust the sink table schema according to your needs.

This feature is supported when copying data from any source into the following sink data stores. You can find the option on *ADF authoring UI* -> *Copy activity sink* -> *Table option* -> *Auto create table*, or via `tableOption` property in copy activity sink payload.

- [Azure SQL Database](<../connector_azure_sql_database/_index.md>)
- [Azure SQL Managed Instance](<../connector_azure_sql_managed_instance/_index.md>)
- [Azure Synapse Analytics](<../connector_azure_sql_data_warehouse/_index.md>)
- [SQL Server](<../connector_sql_server/_index.md>)

![Create sink tables](<../../_media/create_sink_table_93d73c.png>)

## Fault tolerance

By default, the Copy activity stops copying data and returns a failure when source data rows are incompatible with sink data rows. To make the copy succeed, you can configure the Copy activity to skip and log the incompatible rows and copy only the compatible data. See [Copy activity fault tolerance](<../copy_activity_fault_tolerance/_index.md>) for details.

## Data consistency verification

When you move data from source to destination store, copy activity provides an option for you to do extra data consistency verification to ensure the data isn't only successfully copied from source to destination store, but also verified to be consistent between source and destination store. Once inconsistent files have been found during the data movement, you can either abort the copy activity or continue to copy the rest by enabling fault tolerance setting to skip inconsistent files. You can get the skipped file names by enabling session log setting in copy activity. See [Data consistency verification in copy activity](<../copy_activity_data_consistency/_index.md>) for details.

## Session log

You can log your copied file names, which can help you to further ensure the data isn't only successfully copied from source to destination store, but also consistent between source and destination store by reviewing the copy activity session logs. See [Session sign in copy activity](<../copy_activity_log/_index.md>) for details.

## Related content

See the following quickstarts, tutorials, and samples:

- [Copy data from one location to another location in the same Azure Blob storage account](<../../13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_dot_net/_index.md>)
- [Copy data from Azure Blob storage to Azure SQL Database](<../../03_Tutorials/tutorial_copy_data_dot_net/_index.md>)
- [Copy data from a SQL Server database to Azure](<../../03_Tutorials/tutorial_hybrid_copy_powershell/_index.md>)
