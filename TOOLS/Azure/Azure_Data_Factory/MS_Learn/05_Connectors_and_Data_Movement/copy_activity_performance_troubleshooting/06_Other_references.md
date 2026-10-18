---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance_troubleshooting/06_Other_references"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot copy activity performance - Other references

[← Connector and IR performance](<05_Connector_and_IR_performance.md>) · [overview ↑](<_index.md>) · section 6/6 of [Troubleshoot copy activity performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn about how to troubleshoot copy activity performance in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here's performance monitoring and tuning references for some of the supported data stores:

* Azure Blob storage: [Scalability and performance targets for Blob storage](https://learn.microsoft.com/en-us/azure/data-factory/../storage/blobs/scalability-targets) and [Performance and scalability checklist for Blob storage](https://learn.microsoft.com/en-us/azure/data-factory/../storage/blobs/storage-performance-checklist).
* Azure Table storage: [Scalability and performance targets for Table storage](https://learn.microsoft.com/en-us/azure/data-factory/../storage/tables/scalability-targets) and [Performance and scalability checklist for Table storage](https://learn.microsoft.com/en-us/azure/data-factory/../storage/tables/storage-performance-checklist).
* Azure SQL Database: You can [monitor the performance](https://learn.microsoft.com/en-us/azure/azure-sql/database/monitor-tune-overview) and check the Database Transaction Unit (DTU) percentage.
* Azure Synapse Analytics: Its capability is measured in Data Warehouse Units (DWUs). See [Manage compute power in Azure Synapse Analytics (Overview)](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/sql-data-warehouse/sql-data-warehouse-manage-compute-overview).
* Azure Cosmos DB: [Performance levels in Azure Cosmos DB](https://learn.microsoft.com/en-us/azure/cosmos-db/performance-levels).
* SQL Server: [Monitor and tune for performance](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-and-tune-for-performance).
* On-premises file server: [Performance tuning for file servers](https://learn.microsoft.com/en-us/previous-versions//dn567661(v=vs.85)).

## Related content

See the other copy activity articles:

- [Copy activity overview](<../copy_activity_overview/_index.md>)
- [Copy activity performance and scalability guide](<../copy_activity_performance/_index.md>)
- [Copy activity performance optimization features](<../copy_activity_performance_features/_index.md>)
- [Migrate data from your data lake or data warehouse to Azure](<../../13_Authoring_Deployment_and_Scenarios/data_migration_guidance_overview.md>)
- [Migrate data from Amazon S3 to Azure Storage](<../../13_Authoring_Deployment_and_Scenarios/data_migration_guidance_s3_azure_storage/_index.md>)
