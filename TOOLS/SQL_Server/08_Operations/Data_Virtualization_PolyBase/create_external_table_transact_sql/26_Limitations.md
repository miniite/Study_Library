---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/26_Limitations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Limitations

[← Permissions](<25_Permissions.md>) · [Examples →](<27_Examples.md>) · section 26/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 26/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Since the data for an external table isn't under the direct management control of Azure SQL Managed Instance, it can be changed or removed at any time by an external process. As a result, query results against an external table aren't guaranteed to be deterministic. The same query can return different results each time it runs against an external table. Similarly, a query might fail if the external data is moved or removed.

You can create multiple external tables that each reference different external data sources.

Only these Data Definition Language (DDL) statements are allowed on external tables:

- `CREATE TABLE` and `DROP TABLE`
- `CREATE STATISTICS` and `DROP STATISTICS`
- `CREATE VIEW` and `DROP VIEW`

Constructs and operations not supported:

- The `DEFAULT` constraint on external table columns
- Data Manipulation Language (DML) operations of delete, insert, and update

### Table width limitations

The row width limit of 1 MB is based on the maximum size of a single valid row by table definition. If the sum of the column schema is greater than 1 MB, data virtualization queries fail.

### Data type limitations

The following data types can't be used in external tables in Azure SQL Managed Instance:

- **geography**
- **geometry**
- **hierarchyid**
- **image**
- **text**
- **ntext**
- **xml**
- **json**
- Any user-defined type

## Locking

Shared lock on the `SCHEMARESOLUTION` object.
