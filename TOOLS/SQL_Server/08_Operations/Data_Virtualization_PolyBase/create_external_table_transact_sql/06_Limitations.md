---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Limitations

[← Remarks](<05_Remarks.md>) · [Examples →](<07_Examples.md>) · section 6/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Since the data for an external table isn't under the direct management control of SQL Server, it can be changed or removed at any time by an external process. As a result, query results against an external table aren't guaranteed to be deterministic. The same query can return different results each time it runs against an external table. Similarly, a query might fail if the external data is moved or removed.

You can create multiple external tables that each reference different external data sources. If you simultaneously run queries against different Hadoop data sources, then each Hadoop source must use the same 'hadoop connectivity' server configuration setting. For example, you can't simultaneously run a query against a Cloudera Hadoop cluster and a Hortonworks Hadoop cluster since these use different configuration settings. For the configuration settings and supported combinations, see [PolyBase connectivity configuration](<../polybase_connectivity_configuration_transact.md>).

When the external table is using `DELIMITEDTEXT`, `CSV`, `PARQUET`, or `DELTA` as data types, external tables only support statistics for one column per `CREATE STATISTICS` command.

Only these Data Definition Language (DDL) statements are allowed on external tables:

- `CREATE TABLE` and `DROP TABLE`
- `CREATE STATISTICS` and `DROP STATISTICS`
- `CREATE VIEW` and `DROP VIEW`

Constructs and operations not supported:

- A `DEFAULT` constraint on external table columns
- Data Manipulation Language (DML) operations of delete, insert, and update

### Query limitations

PolyBase can consume a maximum of 33k files per folder when running 32 concurrent PolyBase queries. This maximum number includes both files and subfolders in each HDFS folder. If the degree of concurrency is less than 32, a user can run PolyBase queries against folders in HDFS that contain more than 33k files. We recommend that you keep external file paths short and use no more than 30k files per HDFS folder. When too many files are referenced, a Java Virtual Machine (JVM) out-of-memory exception might occur.

### Table width limitations

In SQL Server 2016 (13.x), PolyBase has a row width limit of 32 KB based on the maximum size of a single valid row by table definition. If the sum of the column schema is greater than 32 KB, PolyBase can't query the data.

### Data type limitations

The following data types can't be used in PolyBase external tables:

- **geography**
- **geometry**
- **hierarchyid**
- **image**
- **text**
- **ntext**
- **xml**
- Any user-defined type

### Data source specific limitations

#### Oracle

Oracle synonyms aren't supported for usage with PolyBase.

#### External tables to MongoDB collections that contain arrays

Use [sp_data_source_objects](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-data-source-objects) to detect the collection schema (columns) for MongoDB collections that contain arrays, and manually create the external table. The `sp_data_source_table_columns` stored procedure also automatically performs the flattening via the PolyBase ODBC Driver for MongoDB driver.

## Locking

Shared lock on the `SCHEMARESOLUTION` object.

## Security

The data files for an external table are stored in Hadoop or Azure Blob Storage. These data files are created and managed by your own processes. It's your responsibility to manage the security of the external data.
