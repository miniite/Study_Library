---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/connector_troubleshoot_synapse_sql/05_Error_message_Java_exception_messa"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-synapse-sql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot the Azure Synapse Analytics, Azure SQL Database, SQL Server, Azure SQL Managed Instance, and Amazon RDS for SQL Server connectors in Azure Data Factory and Azure Synapse - Error message: Java exception message: HdfsBridge::CreateRecordReader

[← Error message: Expected data type: DECIMAL(x,x), Offending value](<04_Error_message_Expected_data_type_D.md>) · [Error code: SqlDeniedPublicAccess →](<06_Error_code_SqlDeniedPublicAccess.md>) · section 5/6 of [Troubleshoot the Azure Synapse Analytics, Azure SQL Database, SQL Server, Azure SQL Managed Instance, and Amazon RDS for SQL Server connectors in Azure Data Factory and Azure Synapse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to troubleshoot issues with the Azure Synapse Analytics, Azure SQL Database, SQL Server connectors, Azure SQL Managed Instance, and Amazon RDS for SQL Server in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-synapse-sql](https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-synapse-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Symptoms**: You copy data into Azure Synapse Analytics by using PolyBase and receive the following error:

    `Message=110802;An internal DMS error occurred that caused this operation to fail.  
    Details: Exception: Microsoft.SqlServer.DataWarehouse.DataMovement.Common.ExternalAccess.HdfsAccessException,  
    Message: Java exception raised on call to HdfsBridge_CreateRecordReader.  
    Java exception message:HdfsBridge::CreateRecordReader - Unexpected error encountered creating the record reader.: Error [HdfsBridge::CreateRecordReader - Unexpected error encountered creating the record reader.] occurred while accessing external file.....`

- **Cause**: The cause might be that the schema (total column width) is too large (larger than 1 MB). Check the schema of the target Azure Synapse Analytics table by adding the size of all columns:

    - Int = 4 bytes
    - Bigint = 8 bytes
    - Varchar(n), char(n), binary(n), varbinary(n) = n bytes
    - Nvarchar(n), nchar(n) = n*2 bytes
    - Date = 6 bytes
    - Datetime/(2), smalldatetime = 16 bytes
    - Datetimeoffset = 20 bytes
    - Decimal = 19 bytes
    - Float = 8 bytes
    - Money = 8 bytes
    - Smallmoney = 4 bytes
    - Real = 4 bytes
    - Smallint = 2 bytes
    - Time = 12 bytes
    - Tinyint = 1 byte

- **Resolution**:  
    - Reduce column width to less than 1 MB.
    - Or use a bulk insert approach by disabling PolyBase.

## Error message: The condition specified using HTTP conditional header(s) isn't met

- **Symptoms**: You use SQL query to pull data from Azure Synapse Analytics and receive the following error:

    `...StorageException: The condition specified using HTTP conditional header(s) is not met...`

- **Cause**: Azure Synapse Analytics encountered an issue while querying the external table in Azure Storage.

- **Resolution**: Run the same query in SQL Server Management Studio (SSMS) and check to see whether you get the same result. If you do, open a support ticket to Azure Synapse Analytics and provide your Azure Synapse Analytics server and database name.

## Performance tier is low and leads to copy failure

- **Symptoms**: You copy data into Azure SQL Database and receive the following error: `Database operation failed. Error message from database execution : ExecuteNonQuery requires an open and available Connection. The connection's current state is closed.`

- **Cause**: Azure SQL Database s1 has hit input/output (I/O) limits.

- **Resolution**: Upgrade the Azure SQL Database performance tier to fix the issue.

## Error message: String or binary data is truncated

- **Symptoms**: An error occurs when you copy data into an on-premises Azure SQL Server table.

- **Cause**: The SQL table schema definition has one or more columns with less length than expected.

- **Resolution**: To resolve the issue, try the following:

    1. To troubleshoot which rows have the issue, apply SQL sink [fault tolerance](<../../05_Connectors_and_Data_Movement/copy_activity_fault_tolerance/_index.md>), especially `redirectIncompatibleRowSettings`.

        > **Note**
        > Fault tolerance might require extra execution time, which could lead to higher costs.

    1. Double-check the redirected data against the SQL table schema column length to see which columns need to be updated.

    1. Update the table schema accordingly.

## Error code: FailedDbOperation

- **Message**: `User does not have permission to perform this action.`

- **Recommendation**: Make sure the user configured in the Azure Synapse Analytics connector must have 'CONTROL' permission on the target database while using PolyBase to load data. For more detailed information, refer to this [document](<../../05_Connectors_and_Data_Movement/connector_azure_sql_data_warehouse/12_Use_PolyBase_to_load_data_into_Azu.md#required-database-permission>).

## Error code: Msg 105208

- **Symptoms**: Error code: `Error code: Msg 105208, Level 16, State 1, Line 1 COPY statement failed with the following error when validating value of option 'FROM': '105200;COPY statement failed because the value for option 'FROM' is invalid.'`
- **Cause**: Currently, ingesting data using the COPY command into an Azure Storage account that is using the new DNS partitioning feature results in an error. DNS partition feature enables customers to create up to 5,000 storage accounts per subscription.  
- **Resolutions**: Provision a storage account in a subscription that doesn't use the new [Azure Storage DNS partition feature](https://techcommunity.microsoft.com/t5/azure-storage-blog/public-preview-create-additional-5000-azure-storage-accounts/ba-p/3465466) (currently in Public Preview).
