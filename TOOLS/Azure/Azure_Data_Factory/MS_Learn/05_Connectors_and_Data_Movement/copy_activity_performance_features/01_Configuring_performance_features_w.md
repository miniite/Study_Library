---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/copy_activity_performance_features/01_Configuring_performance_features_w"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-features"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy activity performance optimization features - Configuring performance features with UI + Data Integration Units

[← overview](<_index.md>) · [Self-hosted integration runtime scalability →](<02_Self_hosted_integration_runtime_sc.md>) · section 1/4 of [Copy activity performance optimization features](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about the key features that help you optimize the copy activity performance in Azure Data Factory and Azure Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-features](https://learn.microsoft.com/en-us/azure/data-factory/copy-activity-performance-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Configuring performance features with UI

When you select a Copy activity on the pipeline editor canvas and choose the Settings tab in the activity configuration area below the canvas, you will see options to configure all of the performance features detailed below.

![Shows the Copy activity performance features on the Settings tab for the activity in the pipeline editor.](<../../_media/copy_activity_performance_configuration_700a07.png>)

A Data Integration Unit is a measure that represents the power (a combination of CPU, memory, and network resource allocation) of a single unit within the service. Data Integration Unit only applies to [Azure integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/02_Azure_integration_runtime.md#azure-integration-runtime>), but not [self-hosted integration runtime](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/03_Self_hosted_integration_runtime.md#self-hosted-integration-runtime>).

The allowed DIUs to empower a copy activity run is **between 4 and 256**. If not specified or you choose "Auto" on the UI, the service dynamically applies the optimal DIU setting based on your source-sink pair and data pattern. The following table lists the supported DIU ranges and default behavior in different copy scenarios:

| Copy scenario | Supported DIU range | Default DIUs determined by service |
|:--- |:--- |---- |
| Between file stores |- **Copy from or to single file**: 4 <br>- **Copy from and to multiple files**: 4-256 depending on the number and size of the files <br><br>For example, if you copy data from a folder with 4 large files and choose to preserve hierarchy, the max effective DIU is 16; when you choose to merge file, the max effective DIU is 4. |Between 4 and 32 depending on the number and size of the files |
| From file store to non-file store |- **Copy from single file**: 4 <br/>- **Copy from multiple files**: 4-256 depending on the number and size of the files <br/><br/>For example, if you copy data from a folder with 4 large files, the max effective DIU is 16. |- **Copy into Azure SQL Database or Azure Cosmos DB**: between 4 and 16 depending on the sink tier (DTUs/RUs) and source file pattern<br>- **Copy into Azure Synapse Analytics** using PolyBase or COPY statement: 2<br>- Other scenario: 4 |
| From non-file store to file store |- **Copy from partition-option-enabled data stores** (including [Azure Database for PostgreSQL](<../connector_azure_database_for_postgresql/11_Copy_activity_properties.md#azure-database-for-postgresql-as-source>), [Azure SQL Database](<../connector_azure_sql_database/05_Copy_activity_properties.md#azure-sql-database-as-the-source>), [Azure SQL Managed Instance](<../connector_azure_sql_managed_instance/06_Copy_activity_properties.md#sql-managed-instance-as-a-source>), [Azure Synapse Analytics](<../connector_azure_sql_data_warehouse/06_Copy_Activity_properties.md#azure-synapse-analytics-as-the-source>), [Oracle](<../connector_oracle/06_Copy_activity_properties.md#oracle-as-source>), [Netezza](<../connector_netezza/06_Copy_Activity_properties.md#netezza-as-source>), [SQL Server](<../connector_sql_server/06_Copy_activity_properties.md#sql-server-as-a-source>), and [Teradata](<../connector_teradata/06_Copy_activity_properties.md#teradata-as-source>)): 4-256 when writing to a folder, and 4 when writing to one single file. Note per source data partition can use up to 4 DIUs.<br>- **Other scenarios**: 4 |- **Copy from REST or HTTP**: 1<br/>- **Copy from Amazon Redshift** using UNLOAD: 4<br>- **Other scenario**: 4 |
| Between non-file stores |- **Copy from partition-option-enabled data stores** (including [Azure Database for PostgreSQL](<../connector_azure_database_for_postgresql/11_Copy_activity_properties.md#azure-database-for-postgresql-as-source>), [Azure SQL Database](<../connector_azure_sql_database/05_Copy_activity_properties.md#azure-sql-database-as-the-source>), [Azure SQL Managed Instance](<../connector_azure_sql_managed_instance/06_Copy_activity_properties.md#sql-managed-instance-as-a-source>), [Azure Synapse Analytics](<../connector_azure_sql_data_warehouse/06_Copy_Activity_properties.md#azure-synapse-analytics-as-the-source>), [Oracle](<../connector_oracle/06_Copy_activity_properties.md#oracle-as-source>), [Netezza](<../connector_netezza/06_Copy_Activity_properties.md#netezza-as-source>), [SQL Server](<../connector_sql_server/06_Copy_activity_properties.md#sql-server-as-a-source>), and [Teradata](<../connector_teradata/06_Copy_activity_properties.md#teradata-as-source>)): 4-256 when writing to a folder, and 4 when writing to one single file. Note per source data partition can use up to 4 DIUs.<br/>- **Other scenarios**: 4 |- **Copy from REST or HTTP**: 1<br>- **Other scenario**: 4 |

You can see the DIUs used for each copy run in the copy activity monitoring view or activity output. For more information, see [Copy activity monitoring](<../copy_activity_monitoring/_index.md>). To override this default, specify a value for the `dataIntegrationUnits` property as follows. The *actual number of DIUs* that the copy operation uses at run time is equal to or less than the configured value, depending on your data pattern.

You will be charged **# of used DIUs \* copy duration \* unit price/DIU-hour**. See the current prices [here](https://azure.microsoft.com/pricing/details/data-factory/data-pipeline/). Local currency and separate discounting may apply per subscription type.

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
            "dataIntegrationUnits": 128
        }
    }
]
```
