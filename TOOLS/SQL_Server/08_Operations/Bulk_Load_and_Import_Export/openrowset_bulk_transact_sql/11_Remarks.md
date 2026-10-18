---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/11_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL) - Remarks

[← Permissions](<10_Permissions.md>) · [File metadata functions →](<12_File_metadata_functions.md>) · section 11/33 of [OPENROWSET BULK (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/33)** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A `FROM` clause that you use with `SELECT` can call `OPENROWSET(BULK...)` instead of a table name, with full `SELECT` functionality.
- `OPENROWSET` with the `BULK` option requires a correlation name, also known as a range variable or alias, in the `FROM` clause. If you don't add the `AS <table_alias>`, you get error Message 491: "A correlation name must be specified for the bulk rowset in the from clause."  
- You can specify column aliases. If you don't specify a column alias list, the format file must have column names. Specifying column aliases overrides the column names in the format file. For example:

  - `FROM OPENROWSET(BULK...) AS table_alias`
  - `FROM OPENROWSET(BULK...) AS table_alias(column_alias,...n)`

- A `SELECT...FROM OPENROWSET(BULK...)` statement queries the data in a file directly, without importing the data into a table. 
- A `SELECT...FROM OPENROWSET(BULK...)` statement can list bulk-column aliases by using a format file to specify column names and data types.

- By using `OPENROWSET(BULK...)` as a source table in an `INSERT` or `MERGE` statement, you bulk import data from a data file into a table. For more information, see [Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server](<../import_bulk_data_by_using_bulk_insert_or_open/_index.md>).
- When you use the `OPENROWSET BULK` option with an `INSERT` statement, the `BULK` clause supports table hints. In addition to the regular table hints, such as `TABLOCK`, the `BULK` clause can accept the following specialized table hints: `IGNORE_CONSTRAINTS` (ignores only the `CHECK` and `FOREIGN KEY` constraints), `IGNORE_TRIGGERS`, `KEEPDEFAULTS`, and `KEEPIDENTITY`. For more information, see [Table Hints (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table).
- For information about how to use `INSERT...SELECT * FROM OPENROWSET(BULK...)` statements, see [Bulk Import and Export of Data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/bulk-import-and-export-of-data-sql-server). For information about when row-insert operations that bulk import performs are logged in the transaction log, see [Prerequisites for minimal logging in bulk import](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/prerequisites-for-minimal-logging-in-bulk-import).
- When you use `OPENROWSET (BULK ...)` to import data with the full recovery model, it doesn't optimize logging.

> **Note**
> When you use `OPENROWSET`, it's important to understand how SQL Server handles impersonation. For information about security considerations, see [Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server](<../import_bulk_data_by_using_bulk_insert_or_open/_index.md>).

In Microsoft Fabric Data Warehouse, the following table summarizes supported features:

| Feature           | Supported | Not available |
|-------------------|-----------|----------------------|
| **File formats**  | Parquet, CSV, JSONL | Delta, Azure Cosmos DB, JSON, relational databases |
| **Authentication**| Entra ID/SPN passthrough, public storage | SAS/SAK, SPN, Managed access |
| **Storage**       | Azure Blob Storage, Azure Data Lake Storage, OneLake in Microsoft Fabric |  |
| **Options**       | Only full/absolute URI in `OPENROWSET`  | Relative URI path in `OPENROWSET`, `DATA_SOURCE` |
| **Partitioning**  | You can use the `filepath()` function in a query. |  |

### Bulk importing SQLCHAR, SQLNCHAR, or SQLBINARY data

`OPENROWSET(BULK...)` assumes that, if you don't specify otherwise, the maximum length of `SQLCHAR`, `SQLNCHAR`, or `SQLBINARY` data doesn't exceed 8,000 bytes. If you're importing data in a LOB data field that contains any **varchar(max)**, **nvarchar(max)**, or **varbinary(max)** objects that exceed 8,000 bytes, you must use an XML format file that defines the maximum length for the data field. To specify the maximum length, edit the format file and declare the `MAX_LENGTH` attribute.

> **Note**
> An automatically generated format file doesn't specify the length or maximum length for a LOB field. However, you can edit a format file and specify the length or maximum length manually.

### Bulk exporting or importing SQLXML documents

To bulk export or import SQLXML data, use one of the following data types in your format file.

| Data type | Effect |
| --- | --- |
| `SQLCHAR` or `SQLVARYCHAR` | The data is sent in the client code page, or in the code page implied by the collation. |
| `SQLNCHAR` or `SQLNVARCHAR` | The data is sent as Unicode. |
| `SQLBINARY` or `SQLVARYBIN` | The data is sent without any conversion. |
