---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_as_select_transact_sql/04_Limitations_and_restrictions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL) - Limitations and restrictions

[← Remarks](<03_Remarks.md>) · [Examples →](<05_Examples.md>) · section 4/12 of [CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/12)** - CREATE EXTERNAL TABLE AS SELECT (CETAS) creates an external table and then exports, in parallel, the results of a T-SQL SELECT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because external table data resides outside of the database, backup and restore operations only operate on data stored in the database. As a result, only the metadata is backed up and restored.

The database doesn't verify the connection to the external data source when restoring a database backup that contains an external table. If the original source isn't accessible, the metadata restore of the external table will still succeed, but SELECT operations on the external table fail.

The database doesn't guarantee data consistency between the database and the external data. You, the customer, are solely responsible to maintain consistency between the external data and the database.

Data manipulation language (DML) operations aren't supported on external tables. For example, you can't use the Transact-SQL update, insert, or delete Transact-SQL statements to modify the external data.

CREATE TABLE, DROP TABLE, CREATE STATISTICS, DROP STATISTICS, CREATE VIEW, and DROP VIEW are the only data definition language (DDL) operations allowed on external tables.

> **Note**
> You can't use LOBs larger than **1 MB** with CETAS.

### Limitations and restrictions for Azure Synapse Analytics

- In Azure Synapse Analytics dedicated SQL pools, PolyBase can consume a maximum of 33,000 files per folder when running 32 concurrent PolyBase queries. This maximum number includes both files and subfolders in each HDFS folder. If the degree of concurrency is less than 32, a user can run PolyBase queries against folders in HDFS that contain more than 33,000 files. We recommend that users of Hadoop and PolyBase keep file paths short and use no more than 30,000 files per HDFS folder. When too many files are referenced, a JVM out-of-memory exception occurs.

- In serverless SQL pools, external tables can't be created in a location where you currently have data. To reuse a location that has been used to store data, the location must be manually deleted on ADLS. For more limitations and best practices, see [Filter optimization best practices](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/best-practices-serverless-sql-pool#filter-optimization).

In Azure Synapse Analytics dedicated SQL pools, when `CREATE EXTERNAL TABLE AS SELECT` selects from an RCFile, the column values in the RCFile must not contain the pipe (`|`) character.

[SET ROWCOUNT (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-rowcount-transact-sql) has no effect on CREATE EXTERNAL TABLE AS SELECT. To achieve a similar behavior, use [TOP (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/queries/top-transact-sql).

Review [Naming and Referencing Containers, Blobs, and Metadata](https://learn.microsoft.com/en-us/rest/api/storageservices/naming-and-referencing-containers--blobs--and-metadata) for limitations on file names.

### Character errors

The following characters present in data can cause errors including rejected records with `CREATE EXTERNAL TABLE AS SELECT` to Parquet files.

In Azure Synapse Analytics, this also applies to ORC files.

- `|`
- `"` (quotation mark character)
- `\r\n`
- `\r`
- `\n`

To use `CREATE EXTERNAL TABLE AS SELECT` containing these characters, you must first run the `CREATE EXTERNAL TABLE AS SELECT` statement to export the data to delimited text files where you can then convert them to Parquet or ORC by using an external tool.

## Working with parquet

When working with parquet files, `CREATE EXTERNAL TABLE AS SELECT` will generate one parquet file per available CPU, up to the configured maximum degree of parallelism (MAXDOP). Each file can grow up to 190 GB, after that SQL Server will generate more Parquet files as needed.

The query hint `OPTION (MAXDOP n)` will only affect the SELECT part of `CREATE EXTERNAL TABLE AS SELECT`. It has no influence on the number of parquet files. Only database-level MAXDOP and instance-level MAXDOP is considered.

## Locking

Takes a shared lock on the SCHEMARESOLUTION object.

## Supported data types

CETAS can be used to store result sets with the following SQL data types:

- binary
- varbinary
- char
- varchar
- nchar
- nvarchar
- smalldate
- date
- datetime
- datetime2
- datetimeoffset
- time
- decimal
- numeric
- float
- real
- bigint
- tinyint
- smallint
- int
- bigint
- bit
- money
- smallmoney
