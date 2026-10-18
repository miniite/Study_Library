---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/20_Examples_Azure_Synapse_Analytics"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Examples: Azure Synapse Analytics

[← Arguments](<19_Arguments.md>) · [overview ↑](<_index.md>) · section 20/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Basic example

A basic example for creating a standalone dedicated SQL pool (formerly SQL DW). This creates the database with the smallest max size (10,240 GB), the default collation (SQL_Latin1_General_CP1_CI_AS), and the smallest Gen2 service objective (DW100c).

```sql
CREATE DATABASE TestDW
    (EDITION = 'datawarehouse', SERVICE_OBJECTIVE = 'DW100c');
```

### B. Create a data warehouse database with all the options

An example of creating a 10-terabyte standalone dedicated SQL pool (formerly SQL DW).

```sql
CREATE DATABASE TestDW COLLATE Latin1_General_100_CI_AS_KS_WS
(MAXSIZE = 10240 GB, EDITION = 'datawarehouse', SERVICE_OBJECTIVE = 'DW1000c');
```

### C. Basic example in a Synapse Analytics serverless SQL pool

This creates the database in the serverless pool, specifying a collation (Latin1_General_100_CI_AS_KS_WS).

```sql
CREATE DATABASE TestDW COLLATE Latin1_General_100_CI_AS_KS_WS;
```

## Related content

- [ALTER DATABASE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql)
- [CREATE TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-azure-sql-data-warehouse)
- [DROP DATABASE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-database-transact-sql)
