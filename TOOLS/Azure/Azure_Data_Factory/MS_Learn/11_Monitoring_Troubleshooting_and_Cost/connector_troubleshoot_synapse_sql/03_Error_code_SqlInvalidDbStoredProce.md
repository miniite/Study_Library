---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/connector_troubleshoot_synapse_sql/03_Error_code_SqlInvalidDbStoredProce"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-synapse-sql"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot the Azure Synapse Analytics, Azure SQL Database, SQL Server, Azure SQL Managed Instance, and Amazon RDS for SQL Server connectors in Azure Data Factory and Azure Synapse - Error code: SqlInvalidDbStoredProcedure

[← Error code: SqlOperationFailed](<02_Error_code_SqlOperationFailed.md>) · [Error message: Expected data type: DECIMAL(x,x), Offending value →](<04_Error_message_Expected_data_type_D.md>) · section 3/6 of [Troubleshoot the Azure Synapse Analytics, Azure SQL Database, SQL Server, Azure SQL Managed Instance, and Amazon RDS for SQL Server connectors in Azure Data Factory and Azure Synapse](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to troubleshoot issues with the Azure Synapse Analytics, Azure SQL Database, SQL Server connectors, Azure SQL Managed Instance, and Amazon RDS for SQL Server in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-synapse-sql](https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-synapse-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Message**: `The specified Stored Procedure is not valid. It could be caused by that the stored procedure doesn't return any data. Invalid Stored Procedure script: '%scriptName;'.`

- **Causes and recommendations**: Different causes can lead to this error. Check the following list for possible cause analysis and related recommendation.

  | Cause analysis                                               | Recommendation                                             |
  | :----------------------------------------------------------- | :----------------------------------------------------------- |
  | The specified stored procedure is invalid. | Validate the stored procedure by using SQL Tools. Make sure that the stored procedure can return data.  |
  | The Lookup activity requires the stored procedure to return some value, but the stored procedure code doesn't return any value. | Use the Stored Procedure Activity if the stored procedure is expected to return no data. |

## Error code: SqlInvalidDbQueryString

- **Message**: `The specified SQL Query is not valid. It could be caused by that the query doesn't return any data. Invalid query: '%query;'`

- **Cause**: The specified SQL query is invalid. The cause might be that the query doesn't return any data.

- **Recommendation**:  Validate the SQL query by using SQL Tools. Make sure that the query can return data.

## Error code: SqlInvalidColumnName

- **Message**: `Column '%column;' does not exist in the table '%tableName;', ServerName: '%serverName;', DatabaseName: '%dbName;'.`

- **Cause**: The column can't be found because the configuration might be incorrect.

- **Recommendation**:  Verify the column in the query, *structure* in the dataset, and *mappings* in the activity.

## Error code: SqlBatchWriteTimeout

- **Message**: `Timeouts in SQL write operation.`

- **Cause**: The problem could be caused by an SQL database transient failure.

- **Recommendation**:  Retry the operation. If the problem persists, contact Azure SQL support.

## Error code: SqlBatchWriteTransactionFailed

- **Message**: `SQL transaction commits failed.`

- **Cause**: If exception details constantly indicate a transaction time out, the network latency between the integration runtime and the database is greater than the default threshold of 30 seconds.

- **Recommendation**:  Update the SQL-linked service connection string with a *connection timeout* value that's equal to or greater than 120 and rerun the activity.

- **Cause**: If the exception details intermittently indicate that the SQL connection is broken, it might be a transient network failure or an SQL database side issue.

- **Recommendation**:  Retry the activity and review the SQL database side metrics.

## Error code: SqlBulkCopyInvalidColumnLength

- **Message**: `SQL Bulk Copy failed due to receive an invalid column length from the bcp client.`

- **Cause**: SQL Bulk Copy failed because it received an invalid column length from the bulk copy program (bcp) utility client.

- **Recommendation**:  To identify which row has encountered the problem, enable the fault tolerance feature on the copy activity. This can redirect problematic rows to the storage for further investigation. For more information, see [Fault tolerance of copy activity](<../../05_Connectors_and_Data_Movement/copy_activity_fault_tolerance/_index.md>).

## Error code: SqlConnectionIsClosed

- **Message**: `The connection is closed by SQL Database.`

- **Cause**: The SQL connection is closed by the SQL database when a high concurrent run and the server terminate the connection.

- **Recommendation**:  Retry the connection. If the problem persists, contact Azure SQL support.

## Error code: SqlServerInvalidLinkedServiceCredentialMissing

- **Message**: `The SQL Server linked service is invalid with its credential being missing.`

- **Cause**: The linked service wasn't configured properly.

- **Recommendation**: Validate and fix the SQL server linked service.

## Error code: SqlParallelFailedToDetectPartitionColumn

- **Message**: `Failed to detect the partition column with command '%command;', %message;.`

- **Cause**: There's no primary key or unique key in the table.

- **Recommendation**: Check the table to make sure that a primary key or a unique index is created.

## Error code: SqlParallelFailedToDetectPhysicalPartitions

- **Message**: `Failed to detect the physical partitions with command '%command;', %message;.`

- **Cause**: No physical partitions are created for the table. Check your database.

- **Recommendation**: Reference [Create Partitioned Tables and Indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes?view=sql-server-ver15&preserve-view=true) to solve this issue.

## Error code: SqlParallelFailedToGetPartitionRangeSynapse

- **Message**: `Failed to get the partitions for azure synapse with command '%command;', %message;.`

- **Cause**: No physical partitions are created for the table. Check your database.

- **Recommendation**: Reference [Partitioning tables in dedicated SQL pool](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/sql-data-warehouse/sql-data-warehouse-tables-partition) to solve this issue.

## Error message: Conversion failed when converting from a character string to uniqueidentifier

- **Symptoms**: When you copy data from a tabular data source (such as SQL Server) into Azure Synapse Analytics using staged copy and PolyBase, you receive the following error:

   `ErrorCode=FailedDbOperation,Type=Microsoft.DataTransfer.Common.Shared.HybridDeliveryException,  
    Message=Error happened when loading data into Azure Synapse Analytics.,  
    Source=Microsoft.DataTransfer.ClientLibrary,Type=System.Data.SqlClient.SqlException,  
    Message=Conversion failed when converting from a character string to uniqueidentifier...`

- **Cause**: Azure Synapse Analytics PolyBase can't convert an empty string to a GUID.

- **Resolution**: In the copy activity sink, under PolyBase settings, set the **use type default** option to *false*.
