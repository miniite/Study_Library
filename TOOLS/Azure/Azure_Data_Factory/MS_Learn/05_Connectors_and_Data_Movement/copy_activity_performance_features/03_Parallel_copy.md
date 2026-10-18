---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance_features/03_Parallel_copy"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-features"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy activity performance optimization features - Parallel copy

[← Self-hosted integration runtime scalability](<02_Self_hosted_integration_runtime_sc.md>) · [Staged copy →](<04_Staged_copy.md>) · section 3/4 of [Copy activity performance optimization features](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about the key features that help you optimize the copy activity performance in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-features](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can set parallel copy (`parallelCopies` property in the JSON definition of the Copy activity, or `Degree of parallelism` setting in the **Settings** tab of the Copy activity properties in the user interface) on copy activity to indicate the parallelism that you want the copy activity to use. You can think of this property as the maximum number of threads within the copy activity that read from your source or write to your sink data stores in parallel.

The parallel copy is orthogonal to [Data Integration Units](#data-integration-units) or [Self-hosted IR nodes](#self-hosted-integration-runtime-scalability). It is counted across all the DIUs or Self-hosted IR nodes.

For each copy activity run, by default the service dynamically applies the optimal parallel copy setting based on your source-sink pair and data pattern. 

> **Tip**
> The default behavior of parallel copy usually gives you the best throughput, which is auto-determined by the service based on your source-sink pair, data pattern and number of DIUs or the Self-hosted IR's CPU/memory/node count. Refer to [Troubleshoot copy activity performance](<../copy_activity_performance_troubleshooting/_index.md>) on when to tune parallel copy.

The following table lists the parallel copy behavior:

| Copy scenario | Parallel copy behavior |
| --- | --- |
| Between file stores | `parallelCopies` determines the parallelism **at the file level**. The chunking within each file happens underneath automatically and transparently. It's designed to use the best suitable chunk size for a given data store type to load data in parallel. <br/><br/>The actual number of parallel copies copy activity uses at run time is no more than the number of files you have. If the copy behavior is **mergeFile** into file sink, the copy activity can't take advantage of file-level parallelism. |
| From file store to non-file store | - When copying data into Azure SQL Database or Azure Cosmos DB, default parallel copy also depend on the sink tier (number of DTUs/RUs).<br>- When copying data into Azure Table, default parallel copy is 4. |
| From non-file store to file store | - When copying data from partition-option-enabled data store (including [Azure SQL Database](<../connector_azure_sql_database/05_Copy_activity_properties.md#azure-sql-database-as-the-source>), [Azure SQL Managed Instance](<../connector_azure_sql_managed_instance/06_Copy_activity_properties.md#sql-managed-instance-as-a-source>), [Azure Synapse Analytics](<../connector_azure_sql_data_warehouse/06_Copy_Activity_properties.md#azure-synapse-analytics-as-the-source>), [Oracle](<../connector_oracle/06_Copy_activity_properties.md#oracle-as-source>), [Amazon RDS for Oracle](<../connector_amazon_rds_for_oracle/06_Copy_activity_properties.md#amazon-rds-for-oracle-as-source>), [Netezza](<../connector_netezza/06_Copy_Activity_properties.md#netezza-as-source>), [SAP HANA](<../connector_sap_hana/05_Copy_activity_properties.md#sap-hana-as-source>), [SAP Open Hub](<../connector_sap_business_warehouse_open_hub/08_Copy_activity_properties.md#sap-bw-open-hub-as-source>), [SAP Table](<../connector_sap_table/06_Copy_activity_properties.md#sap-table-as-source>), [SQL Server](<../connector_sql_server/06_Copy_activity_properties.md#sql-server-as-a-source>), [Amazon RDS for SQL Server](<../connector_amazon_rds_for_sql_server/06_Copy_activity_properties.md#amazon-rds-for-sql-server-as-a-source>) and [Teradata](<../connector_teradata/06_Copy_activity_properties.md#teradata-as-source>)), default parallel copy is 4. The actual number of parallel copies copy activity uses at run time is no more than the number of data partitions you have. When use Self-hosted Integration Runtime and copy to Azure Blob/ADLS Gen2, note the max effective parallel copy is 4 or 5 per IR node.<br>- For other scenarios, parallel copy doesn't take effect. Even if parallelism is specified, it's not applied. |
| Between non-file stores | - When copying data into Azure SQL Database or Azure Cosmos DB, default parallel copy also depend on the sink tier (number of DTUs/RUs).<br/>- When copying data from partition-option-enabled data store (including [Azure SQL Database](<../connector_azure_sql_database/05_Copy_activity_properties.md#azure-sql-database-as-the-source>), [Azure SQL Managed Instance](<../connector_azure_sql_managed_instance/06_Copy_activity_properties.md#sql-managed-instance-as-a-source>), [Azure Synapse Analytics](<../connector_azure_sql_data_warehouse/06_Copy_Activity_properties.md#azure-synapse-analytics-as-the-source>), [Oracle](<../connector_oracle/06_Copy_activity_properties.md#oracle-as-source>), [Amazon RDS for Oracle](<../connector_amazon_rds_for_oracle/06_Copy_activity_properties.md#amazon-rds-for-oracle-as-source>), [Netezza](<../connector_netezza/06_Copy_Activity_properties.md#netezza-as-source>), [SAP HANA](<../connector_sap_hana/05_Copy_activity_properties.md#sap-hana-as-source>), [SAP Open Hub](<../connector_sap_business_warehouse_open_hub/08_Copy_activity_properties.md#sap-bw-open-hub-as-source>), [SAP Table](<../connector_sap_table/06_Copy_activity_properties.md#sap-table-as-source>), [SQL Server](<../connector_sql_server/06_Copy_activity_properties.md#sql-server-as-a-source>), [Amazon RDS for SQL Server](<../connector_amazon_rds_for_sql_server/06_Copy_activity_properties.md#amazon-rds-for-sql-server-as-a-source>) and [Teradata](<../connector_teradata/06_Copy_activity_properties.md#teradata-as-source>)), default parallel copy is 4.<br>- When copying data into Azure Table, default parallel copy is 4. |

To control the load on machines that host your data stores, or to tune copy performance, you can override the default value and specify a value for the `parallelCopies` property. The value must be an integer greater than or equal to 1. At run time, for the best performance, the copy activity uses a value that is less than or equal to the value that you set.

When you specify a value for the `parallelCopies` property, take the load increase on your source and sink data stores into account. Also consider the load increase to the self-hosted integration runtime if the copy activity is empowered by it. This load increase happens especially when you have multiple activities or concurrent runs of the same activities that run against the same data store. If you notice that either the data store or the self-hosted integration runtime is overwhelmed with the load, decrease the `parallelCopies` value to relieve the load.

**Example:**

```json
"activities":[
    {
        "name": "Sample copy activity",
        "type": "Copy",
        "inputs": [...],
        "outputs": [...],
        "typeProperties": {
            "source": {
                "type": "BlobSource",
            },
            "sink": {
                "type": "AzureDataLakeStoreSink"
            },
            "parallelCopies": 32
        }
    }
]
```
