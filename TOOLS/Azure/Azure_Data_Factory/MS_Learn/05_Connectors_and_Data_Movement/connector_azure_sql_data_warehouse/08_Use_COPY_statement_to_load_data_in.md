---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/08_Use_COPY_statement_to_load_data_in"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-data-warehouse"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy and transform data in Azure Synapse Analytics by using Azure Data Factory or Synapse pipelines - Use COPY statement to load data into Azure Synapse Analytics

[← Parallel copy from Azure Synapse Analytics](<07_Parallel_copy_from_Azure_Synapse_A.md>) · [Use PolyBase to load data into Azure Synapse Analytics →](<09_Use_PolyBase_to_load_data_into_Azu.md>) · section 8/14 of [Copy and transform data in Azure Synapse Analytics by using Azure Data Factory or Synapse pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/14)** - Learn how to copy data to and from Azure Synapse Analytics, and transform data in Azure Synapse Analytics by using Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-data-warehouse](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-sql-data-warehouse); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using [COPY statement](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql) is a simple and flexible way to load data into Azure Synapse Analytics with high throughput. To learn more details, check [Bulk load data using the COPY statement](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/sql-data-warehouse/quickstart-bulk-load-copy-tsql)

- If your source data is in **Azure Blob or Azure Data Lake Storage Gen2**, and the **format is COPY statement compatible**, you can use copy activity to directly invoke COPY statement to let Azure Synapse Analytics pull the data from source. For details, see **[Direct copy by using COPY statement](#direct-copy-by-using-copy-statement)**.
- If your source data store and format isn't originally supported by COPY statement, use the **[Staged copy by using COPY statement](#staged-copy-by-using-copy-statement)** feature instead. The staged copy feature also provides you better throughput. It automatically converts the data into COPY statement compatible format, stores the data in Azure Blob storage, then calls COPY statement to load data into Azure Synapse Analytics.

>**Tip**
>When using COPY statement with Azure Integration Runtime, effective [Data Integration Units (DIU)](<../copy_activity_performance_features/_index.md>) is always 2. Tuning the DIU doesn't impact the performance, as loading data from storage is powered by the Azure Synapse engine.

### Direct copy by using COPY statement

Azure Synapse Analytics COPY statement directly supports Azure Blob and Azure Data Lake Storage Gen2. If your source data meets the criteria described in this section, use COPY statement to copy directly from the source data store to Azure Synapse Analytics. Otherwise, use [Staged copy by using COPY statement](#staged-copy-by-using-copy-statement). The service checks the settings and fails the copy activity run if the criteria is not met.

1. The **source linked service and format** are with the following types and authentication methods:

    | Supported source data store type                             | Supported format           | Supported source authentication type                         |
    | :----------------------------------------------------------- | -------------------------- | :----------------------------------------------------------- |
    | [Azure Blob](<../connector_azure_blob_storage/_index.md>)                | [Delimited text](<../format_delimited_text/_index.md>)             | Account key authentication, shared access signature authentication, service principal authentication (using ServicePrincipalKey), system-assigned managed identity authentication |
    | &nbsp;                                                       | [Parquet](<../format_parquet/_index.md>)                    | Account key authentication, shared access signature authentication |
    | &nbsp;                                                       | [ORC](<../format_orc/_index.md>)                        | Account key authentication, shared access signature authentication |
    | [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/_index.md>) | [Delimited text](<../format_delimited_text/_index.md>)<br/>[Parquet](<../format_parquet/_index.md>)<br/>[ORC](<../format_orc/_index.md>) | Account key authentication, service principal authentication (using ServicePrincipalKey), shared access signature authentication, system-assigned managed identity authentication |

    >**Important**
    >- When you use managed identity authentication for your storage linked service, learn the needed configurations for [Azure Blob](<../connector_azure_blob_storage/_index.md>) and [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/_index.md>) respectively.
    >- If your Azure Storage is configured with VNet service endpoint, you must use managed identity authentication with "allow trusted Microsoft service" enabled on storage account, refer to [Impact of using VNet Service Endpoints with Azure storage](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/vnet-service-endpoint-rule-overview#impact-of-using-virtual-network-service-endpoints-with-azure-storage).

2. Format settings are with the following:

   1. For **Parquet**: `compression` can be **no compression**, **Snappy**, or **``GZip``**.
   2. For **ORC**: `compression` can be **no compression**, **```zlib```**, or **Snappy**.
   3. For **Delimited text**:
      1. `rowDelimiter` is explicitly set as **single character** or "**\r\n**", the default value is not supported.
      2. `nullValue` is left as default or set to **empty string** ("").
      3. `encodingName` is left as default or set to **utf-8 or utf-16**.
      4. `escapeChar` must be same as `quoteChar`, and is not empty.
      5. `skipLineCount` is left as default or set to 0.
      6. `compression` can be **no compression** or **``GZip``**.

3. If your source is a folder, `recursive` in copy activity must be set to true, and `wildcardFilename` need to be `*` or `*.*`. 

4. `wildcardFolderPath` , `wildcardFilename` (other than `*`or `*.*`), `modifiedDateTimeStart`, `modifiedDateTimeEnd`, `prefix`, `enablePartitionDiscovery` and `additionalColumns` are not specified.

The following COPY statement settings are supported under `allowCopyCommand` in copy activity:

| Property          | Description                                                  | Required                                      |
| :---------------- | :----------------------------------------------------------- | :-------------------------------------------- |
| defaultValues | Specifies the default values for each target column in Azure Synapse Analytics.  The default values in the property overwrite the DEFAULT constraint set in the data warehouse, and identity column cannot have a default value. | No |
| additionalOptions | Additional options that will be passed to an Azure Synapse Analytics COPY statement directly in "With" clause in [COPY statement](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql). Quote the value as needed to align with the COPY statement requirements. | No |

```json
"activities":[
    {
        "name": "CopyFromAzureBlobToSQLDataWarehouseViaCOPY",
        "type": "Copy",
        "inputs": [
            {
                "referenceName": "ParquetDataset",
                "type": "DatasetReference"
            }
        ],
        "outputs": [
            {
                "referenceName": "AzureSQLDWDataset",
                "type": "DatasetReference"
            }
        ],
        "typeProperties": {
            "source": {
                "type": "ParquetSource",
                "storeSettings":{
                    "type": "AzureBlobStorageReadSettings",
                    "recursive": true
                }
            },
            "sink": {
                "type": "SqlDWSink",
                "allowCopyCommand": true,
                "copyCommandSettings": {
                    "defaultValues": [
                        {
                            "columnName": "col_string",
                            "defaultValue": "DefaultStringValue"
                        }
                    ],
                    "additionalOptions": {
                        "MAXERRORS": "10000",
                        "DATEFORMAT": "'ymd'"
                    }
                }
            },
            "enableSkipIncompatibleRow": true
        }
    }
]
```

### Staged copy by using COPY statement

When your source data is not natively compatible with COPY statement, enable data copying via an interim staging Azure Blob or Azure Data Lake Storage Gen2 (it can't be Azure Premium Storage). In this case, the service automatically converts the data to meet the data format requirements of COPY statement. Then it invokes COPY statement to load data into Azure Synapse Analytics. Finally, it cleans up your temporary data from the storage. See [Staged copy](<../copy_activity_performance_features/04_Staged_copy.md#staged-copy>) for details about copying data via a staging.

To use this feature, create an [Azure Blob Storage linked service](<../connector_azure_blob_storage/03_Linked_service_properties.md#linked-service-properties>) or [Azure Data Lake Storage Gen2 linked service](<../connector_azure_data_lake_storage/03_Linked_service_properties.md#linked-service-properties>) with **account key or system-managed identity authentication** that refers to the Azure storage account as the interim storage.

>**Important**
>- When you use managed identity authentication for your staging linked service, learn the needed configurations for [Azure Blob](<../connector_azure_blob_storage/_index.md>) and [Azure Data Lake Storage Gen2](<../connector_azure_data_lake_storage/_index.md>) respectively. You also need to grant permissions to your Azure Synapse Analytics workspace managed identity in your staging Azure Blob Storage or Azure Data Lake Storage Gen2 account. To learn how to grant this permission, see [Grant permissions to workspace managed identity](https://learn.microsoft.com/en-us/azure/synapse-analytics/security/how-to-grant-workspace-managed-identity-permissions).
>- If your staging Azure Storage is configured with VNet service endpoint, you must use managed identity authentication with "allow trusted Microsoft service" enabled on storage account, refer to [Impact of using VNet Service Endpoints with Azure storage](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/vnet-service-endpoint-rule-overview#impact-of-using-virtual-network-service-endpoints-with-azure-storage).

>**Important**
>If your staging Azure Storage is configured with Managed Private Endpoint and has the storage firewall enabled, you must use managed identity authentication and grant Storage Blob Data Reader permissions to the Synapse SQL Server to ensure it can access the staged files during the COPY statement load.

```json
"activities":[
    {
        "name": "CopyFromSQLServerToSQLDataWarehouseViaCOPYstatement",
        "type": "Copy",
        "inputs": [
            {
                "referenceName": "SQLServerDataset",
                "type": "DatasetReference"
            }
        ],
        "outputs": [
            {
                "referenceName": "AzureSQLDWDataset",
                "type": "DatasetReference"
            }
        ],
        "typeProperties": {
            "source": {
                "type": "SqlSource",
            },
            "sink": {
                "type": "SqlDWSink",
                "allowCopyCommand": true
            },
            "stagingSettings": {
                "linkedServiceName": {
                    "referenceName": "MyStagingStorage",
                    "type": "LinkedServiceReference"
                }
            }
        }
    }
]
```
