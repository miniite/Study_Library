---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/11_T_SQL_building_blocks_for_PolyBase"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - T-SQL building blocks for PolyBase - BULK INSERT vs. OPENROWSET(BULK): Which one should I use?

[← T-SQL building blocks for PolyBase - When to use OPENROWSET vs. external tables](<10_T_SQL_building_blocks_for_PolyBase.md>) · [T-SQL building blocks for PolyBase - Useful metadata functions →](<12_T_SQL_building_blocks_for_PolyBase.md>) · section 11/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Both `BULK INSERT` and `OPENROWSET(BULK ...)` import data from files into SQL Server by using the same underlying bulk-load engine. However, they differ in syntax, flexibility, and what you can do with the results. The following table summarizes the key differences:

> **Note**
> The standalone `BULK INSERT` statement isn't supported in SQL database in Fabric. To ingest data, use `INSERT ... SELECT` with `OPENROWSET(BULK ...)` against OneLake.

| Capability | `BULK INSERT` | `OPENROWSET(BULK ...)` |
| --- | --- | --- |
| **Basic purpose** | Loads data from a file directly into a *target table* | Returns a *rowset* that you use in a `SELECT` or `INSERT ... SELECT` statement |
| **Usage pattern** | Standalone statement: `BULK INSERT <table> FROM '<file>'` | Must be used inside a query: `SELECT * FROM OPENROWSET(BULK ...)` or `INSERT INTO <table> SELECT * FROM OPENROWSET(BULK ...)` |
| **Requires a target table?** | Yes. Always writes directly to a table | No. You can `SELECT` from it without inserting anywhere, or insert into any table or temp table |
| **Column transformations during load** | Limited support. The data flows from file to table as-is (mapping controlled by format file or column order) | Full support. You can add expressions, `CAST`, `WHERE` filters, `JOIN` other tables, and computed columns in the surrounding `SELECT` |
| **Table hints** | The `WITH` clause includes support for `BATCHSIZE`, `CHECK_CONSTRAINTS`, `FIRE_TRIGGERS`, `KEEPIDENTITY`, `KEEPNULLS`, `TABLOCK`, and more | Supports table hints via the `INSERT ... SELECT * FROM OPENROWSET(BULK ...) WITH (TABLOCK, IGNORE_CONSTRAINTS, ...)` syntax |
| **Large-object (LOB) single-value import** | Not supported | Yes. Supports `SINGLE_BLOB`, `SINGLE_CLOB`, `SINGLE_NCLOB` to import an entire file as one **varbinary(max)**, **varchar(max)**, or **nvarchar(max)** value |
| **Format files** | Yes. Supported via (XML and non-XML) | Yes. Supported (XML and non-XML) |
| **Cloud file access** | `DATA_SOURCE` supports Azure Blob Storage in SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance. SQL Server 2019 CU11 and later updates also support ADLS Gen2. S3-compatible storage isn't supported. | `DATA_SOURCE` supports Azure Blob Storage in SQL Server 2017 (14.x) and later versions, ADLS Gen2 in SQL Server 2019 CU11 and later versions, and S3-compatible storage in SQL Server 2022 (16.x) and later versions. Azure SQL Database and Azure SQL Managed Instance support Azure Blob Storage and ADLS Gen2. SQL database in Fabric supports OneLake and external storage through OneLake shortcuts. |
| **Parquet or Delta files** | Not supported. Only CSV/delimited text | Yes. SQL Server 2022 (16.x) and later versions, Azure SQL Managed Instance, and Azure SQL Database support `FORMAT = 'PARQUET'` and `FORMAT = 'DELTA'`; SQL database in Fabric support `FORMAT = 'PARQUET'` but not `DELTA`. For more information, see [OPENROWSET BULK (Transact-SQL)](<../../Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/_index.md>). |
| **Permission required** | `ADMINISTER BULK OPERATIONS` or `ADMINISTER DATABASE BULK OPERATIONS`, plus `INSERT` on the target table | `ADMINISTER BULK OPERATIONS` or `ADMINISTER DATABASE BULK OPERATIONS` |
| **Minimal logging** | Yes. Supported under simple or bulk-logged recovery models with `TABLOCK` | Yes. Supported when used with `INSERT ... SELECT` and `TABLOCK` |

- `BULK INSERT` loads data from a file directly into a target table, while `OPENROWSET(BULK ...)` returns a rowset that you can use in a `SELECT` or `INSERT ... SELECT` statement.
- `BULK INSERT` is a standalone statement, while `OPENROWSET(BULK ...)` must be used inside a query such as `SELECT * FROM OPENROWSET(BULK ...)` or `INSERT INTO <table> SELECT * FROM OPENROWSET(BULK ...)`.
- `BULK INSERT` always writes directly to a target table, while `OPENROWSET(BULK ...)` can `SELECT` from a file without inserting anywhere or insert into any table or temp table.
- `BULK INSERT` has limited support for column transformations because data flows from the file to the table as-is, with mapping controlled by a format file or column order. `OPENROWSET(BULK ...)` supports expressions, `CAST`, `WHERE` filters, `JOIN`s, and computed columns in the surrounding `SELECT`.
- `BULK INSERT` uses a `WITH` clause for `BATCHSIZE`, `CHECK_CONSTRAINTS`, `FIRE_TRIGGERS`, `KEEPIDENTITY`, `KEEPNULLS`, `TABLOCK`, and other hints. `OPENROWSET(BULK ...)` supports table hints through `INSERT ... SELECT * FROM OPENROWSET(BULK ...) WITH (TABLOCK, IGNORE_CONSTRAINTS, ...)`.
- `BULK INSERT` doesn't support large-object single-value import. `OPENROWSET(BULK ...)` supports `SINGLE_BLOB`, `SINGLE_CLOB`, and `SINGLE_NCLOB` to import an entire file as one **varbinary(max)**, **varchar(max)**, or **nvarchar(max)** value, respectively.
- Both `BULK INSERT` and `OPENROWSET(BULK ...)` support XML and non-XML format files.
- For cloud file access with `BULK INSERT`, the `DATA_SOURCE` parameter supports Azure Blob Storage in SQL Server 2017 (14.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance. SQL Server 2019 CU11 and later updates also support ADLS Gen2, but `BULK INSERT` doesn't support S3-compatible storage. For `OPENROWSET(BULK ...)`, `DATA_SOURCE` supports Azure Blob Storage in SQL Server 2017 (14.x) and later versions, ADLS Gen2 in SQL Server 2019 CU11 and later versions, and S3-compatible storage in SQL Server 2022 (16.x) and later versions. Azure SQL Database and Azure SQL Managed Instance support Azure Blob Storage and ADLS Gen2. SQL database in Fabric supports OneLake and external storage through OneLake shortcuts.
- `BULK INSERT` doesn't support Parquet or Delta files and supports only CSV or delimited text. `OPENROWSET(BULK ...)` supports `FORMAT = 'PARQUET'` and `FORMAT = 'DELTA'` in SQL Server 2022 (16.x) and later versions, Azure SQL Database, and Azure SQL Managed Instance. SQL database in Fabric supports `FORMAT = 'PARQUET'` but not `FORMAT = 'DELTA'`. For more information, see [OPENROWSET BULK (Transact-SQL)](<../../Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/_index.md>).
- `BULK INSERT` requires `ADMINISTER BULK OPERATIONS` or `ADMINISTER DATABASE BULK OPERATIONS` plus `INSERT` permission on the target table, while `OPENROWSET(BULK ...)` requires `ADMINISTER BULK OPERATIONS` or `ADMINISTER DATABASE BULK OPERATIONS`.
- `BULK INSERT` supports minimal logging under the simple or bulk-logged recovery model with `TABLOCK`. `OPENROWSET(BULK ...)` supports minimal logging when it's used with `INSERT ... SELECT` and `TABLOCK`.

#### When to choose BULK INSERT

Use `BULK INSERT` when you have a straightforward file-to-table load and don't need to transform, filter, or join data during the import. It uses simpler syntax for CSV or other delimited files:

This example query loads a CSV file from Azure Blob Storage directly into a table.

```sql
BULK INSERT Sales.Invoices
FROM 'invoices/inv-2025-01.csv'
WITH (
    DATA_SOURCE = 'MyAzureBlobStorage',
    FORMAT = 'CSV',
    FIRSTROW = 2,
    FIELDTERMINATOR = ',',
    ROWTERMINATOR = '\n'
);
```

This example query loads a local file with a format file for column mapping.

```sql
BULK INSERT dbo.Products
FROM 'C:\Data\products.csv'
WITH (
    FORMATFILE = 'C:\Data\products.fmt',
    FIRSTROW = 2,
    TABLOCK
);
```

#### When to choose OPENROWSET(BULK)

Use `OPENROWSET(BULK ...)` when you need one or more of the following conditions:

- Use `OPENROWSET(BULK ...)` to query or preview file data without creating a table first.
- Use `OPENROWSET(BULK ...)` to transform, filter, or join data during import.
- Use `OPENROWSET(BULK ...)` to load Parquet or Delta files because `BULK INSERT` doesn't support these formats.
- Use `OPENROWSET(BULK ...)` to import an entire file as a single LOB value with `SINGLE_BLOB`, `SINGLE_CLOB`, or `SINGLE_NCLOB`.

This example query previews a CSV file from Azure Blob Storage without inserting the data anywhere.

```sql
SELECT TOP 10 *
FROM OPENROWSET (
    BULK 'invoices/inv-2025-01.csv',
    DATA_SOURCE = 'MyAzureBlobStorage',
    FORMAT = 'CSV',
    FIRSTROW = 2,
    FIELDTERMINATOR = ','
) AS src;
```

This example query inserts data with transformation and filtering.

```sql
INSERT INTO Sales.Invoices (InvoiceDate, Amount, Customer)
SELECT CAST (InvoiceDate AS DATE),
       Amount * 1.1, -- Apply a 10% markup
       UPPER(Customer)
FROM OPENROWSET (
    BULK 'invoices/inv-2025-01.csv',
    DATA_SOURCE = 'MyAzureBlobStorage',
    FORMAT = 'CSV',
    FIRSTROW = 2
) WITH (
    InvoiceDate VARCHAR (10),
    Amount DECIMAL (18, 2),
    Customer VARCHAR (100)
) AS src
WHERE Amount IS NOT NULL;
```

This example query loads a Parquet file (not possible with `BULK INSERT`).

```sql
INSERT INTO Sales.Invoices
SELECT *
FROM OPENROWSET (
    BULK 'data/invoices/*.parquet',
    DATA_SOURCE = 'MyAzureStorage',
    FORMAT = 'PARQUET') AS src;
```

This example query imports an entire XML file as a single **varbinary(max)** value.

```sql
INSERT INTO dbo.XmlDocuments (DocContent)
SELECT BulkColumn
FROM OPENROWSET (
    BULK 'C:\Data\catalog.xml',
    SINGLE_BLOB
) AS x;
```

> **Tip**
> One approach is to start with `OPENROWSET(BULK ...)` in a `SELECT` to explore and validate file data, then switch to `BULK INSERT` for the final production load if you don't need transformations. If you need Parquet or Delta support or inline filtering, stay with `OPENROWSET`.

For more information, see the following related guides:

- The [Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server](<../../Bulk_Load_and_Import_Export/import_bulk_data_by_using_bulk_insert_or_open/_index.md>) article provides a detailed side-by-side guide with security considerations.
- The [Bulk Import and Export of Data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/bulk-import-and-export-of-data-sql-server) article provides an overview of all bulk data movement methods, including **bcp**, `BULK INSERT`, and `OPENROWSET`.
- The [BULK INSERT (Transact-SQL)](<../../Bulk_Load_and_Import_Export/bulk_insert_transact_sql/_index.md>) article provides the full T-SQL reference for `BULK INSERT`.
- The [OPENROWSET BULK (Transact-SQL)](<../../Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/_index.md>) article provides the full T-SQL reference for `OPENROWSET(BULK ...)`.
- The [Examples of bulk access to data in Azure Blob Storage](<../../Bulk_Load_and_Import_Export/examples_of_bulk_access_to_data_in_azure_blob.md>) article provides side-by-side examples that use both methods with Azure Storage.
- The [Bulk import large-object data with OPENROWSET Bulk Rowset Provider (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/bulk-import-large-object-data-with-openrowset-bulk-rowset-provider) article provides `SINGLE_BLOB`, `SINGLE_CLOB`, and `SINGLE_NCLOB` examples.
- The [Use a format file to bulk import data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-bulk-import-data-sql-server) article explains format file usage with both methods.
  - For guidance about preserving nulls or applying default values during bulk import, see [Keep nulls or default values during bulk import (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/keep-nulls-or-use-default-values-during-bulk-import-sql-server).
  - For guidance about preserving identity values during bulk import, see [Keep identity values when bulk importing data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/keep-identity-values-when-bulk-importing-data-sql-server).
