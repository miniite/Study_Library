---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/12_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Remarks

[← Arguments](<11_Arguments.md>) · [Database copies →](<13_Database_copies.md>) · section 12/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databases in Azure SQL Database have several default settings that are set when the database is created. For more information about these default settings, see the list of values in [DATABASEPROPERTYEX](https://learn.microsoft.com/en-us/sql/t-sql/functions/databasepropertyex-transact-sql).

`MAXSIZE` provides the ability to limit the size of the database. If the size of the database reaches its `MAXSIZE`, you receive error code 40544. When this occurs, you can't insert or update data, or create new objects (such as tables, stored procedures, views, and functions). However, you can still read and delete data, truncate tables, drop tables and indexes, and rebuild indexes. You can then update `MAXSIZE` to a value larger than your current database size or delete some data to free storage space. There might be as much as a 15-minute delay before you can insert new data.

To change the size, edition, or service objective values later, use [ALTER DATABASE (Azure SQL Database)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql).
