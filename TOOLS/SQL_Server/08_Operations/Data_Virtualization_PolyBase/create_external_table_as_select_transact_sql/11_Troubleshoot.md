---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_as_select_transact_sql/11_Troubleshoot"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL) - Troubleshoot

[← Disabled by default](<10_Disabled_by_default.md>) · [Examples →](<12_Examples.md>) · section 11/12 of [CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - CREATE EXTERNAL TABLE AS SELECT (CETAS) creates an external table and then exports, in parallel, the results of a T-SQL SELECT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For more steps to troubleshoot data virtualization in Azure SQL Managed Instance, see [Troubleshoot](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview#troubleshoot). Error handling and common error messages for CETAS in Azure SQL Managed Instance follows.

### Error handling

When `CREATE EXTERNAL TABLE AS SELECT` exports data to a text-delimited file, there's no rejection file for rows that fail to export.

When you create the external table, the database attempts to connect to the external location. If the connection fails, the command fails, and the external table won't be created. It can take a minute or more for the command to fail because the database retries the connection at least three times.

### Common error messages

These common error messages have quick explanations for CETAS for Azure SQL Managed Instance.  

1. Specifying a location already existing in the storage. 

   Solution: Clear storage location (including snapshot), or change location parameter in query.

   Sample error message: `Msg 15842: Cannot create external table. External table location already exists.`

1. Column values formatted using JSON objects. 

   Solution: Convert value column to a single VARCHAR or NVARCHAR column, or a set of columns with explicitly defined types.

   Sample error message: `Msg 16549: Values in column value are formatted as JSON objects and cannot be written using CREATE EXTERNAL TABLE AS SELECT.`

1. Location parameter invalid (for example, multiple `//`). 

   Solution: Fix location parameter.

   Sample error message: `Msg 46504: External option 'LOCATION' is not valid. Ensure that the length and range are appropriate.`

1. Missing one of the required options (DATA_SOURCE, FILE_FORMAT, LOCATION). 

   Solution: Add the missing parameter to CETAS query.

   Sample error message: `Msg 46505: Missing required external DDL option 'FILE_FORMAT'`

1. Access problems (invalid credential, expired credential or credential with insufficient permissions). Alternate possibility is an invalid path, where the SQL managed instance received an Error 404 from storage.

   Solution: Verify credential validity and permissions. Alternatively, validate the path is valid and storage exists. Use the URL path `adls://<container>@<storage_account>.blob.core.windows.net/<path>/`.

   Sample error message: `Msg 15883: Access check for '<Read/Write>' operation against '<Storage>' failed with HRESULT = '0x...'`

1. Location part of DATA_SOURCE contains wildcards.

   Solution: Remove wildcards from the location.

   Sample error message: `Msg 16576: Location provided by DATA_SOURCE '<data source name>' cannot contain any wildcards.`

1. Number of wildcards in LOCATION parameter and number of partitioned columns do not match. 

   Solution: Ensure same number of wildcards in LOCATION as partition columns.

   Sample error message: `Msg 16577: Number of wildcards in LOCATION must match the number of columns in PARTITION clause.`

1. Column name in PARTITION clause does not match any columns in the list. 

   Solution: Make sure that columns in PARTITION are valid.

   Sample error message: `Msg 16578: The column name '<column name>' specified in the PARTITION option does not match any column specified in the column list`

1. Column specified more than once in PARTITION list. 

   Solution: Make sure that columns in PARTITION clause are unique.

   Sample error message: `Msg 16579: A column has been specified more than once in the PARTITION list. Column '<column name>' is specified more than once.`

1. Column was specified more than once in PARTITION list, or it matches no columns from SELECT list. 

   Solution: Ensure no duplicates are there in partition list, and the partition columns exist in SELECT part.

   Sample error messages: `Msg 11569: Column <column name> has been specified more than once in the partition columns list. Please try again with a valid parameter.` or `Msg 11570: Column <column name> specified in the partition columns list does not match any columns in SELECT clause. Please try again with a valid parameter.`

1. Using all columns in PARTITION list. 

   Solution: At least one of the columns from SELECT part must not be in PARTITION part of the query.

   Sample error message: `Msg 11571: All output columns in DATA_EXPORT query are declared as PARTITION columns. DATA_EXPORT query requires at least one column to export.`

1. Feature is disabled. 

   Solution: Enable the feature, using the [Disabled by default](#disabled-by-default) section in this article. 

   Sample error message: `Msg 46552: Writing into an external table is disabled. See 'https://go.microsoft.com/fwlink/?linkid=2201073' for more information`

## Locking

Takes a shared lock on the SCHEMARESOLUTION object.
