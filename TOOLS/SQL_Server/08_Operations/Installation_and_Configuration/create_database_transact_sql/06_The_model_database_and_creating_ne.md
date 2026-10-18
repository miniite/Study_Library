---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/06_The_model_database_and_creating_ne"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - The model database and creating new databases

[← Database snapshots](<05_Database_snapshots.md>) · [Permissions →](<07_Permissions.md>) · section 6/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All user-defined objects in the [model database](https://learn.microsoft.com/en-us/sql/relational-databases/databases/model-database) are copied to all newly created databases. You can add any objects, such as tables, views, stored procedures, data types, and so on, to the `model` database to be included in all newly created databases.

When a `CREATE DATABASE <database_name>` statement is specified without additional size parameters, the primary data file is made the same size as the primary file in the `model` database.

Unless `FOR ATTACH` is specified, each new database inherits the database option settings from the `model` database. For example, the database option *auto shrink* is set to **true** in `model` and in any new databases you create. If you change the options in the `model` database, these new option settings are used in any new databases you create. Changing operations in the `model` database doesn't affect existing databases. If FOR ATTACH is specified on the `CREATE DATABASE` statement, the new database inherits the database option settings of the original database.

## View database information

You can use catalog views, system functions, and system stored procedures to return information about databases, files, and filegroups. For more information, see [System views](https://learn.microsoft.com/en-us/sql/t-sql/language-reference).
