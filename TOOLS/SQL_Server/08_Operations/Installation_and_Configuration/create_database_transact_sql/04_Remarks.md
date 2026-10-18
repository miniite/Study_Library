---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/04_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Remarks

[← Arguments](<03_Arguments.md>) · [Database snapshots →](<05_Database_snapshots.md>) · section 4/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [master database](https://learn.microsoft.com/en-us/sql/relational-databases/databases/master-database) should be backed up whenever a user database is created, modified, or dropped.

The `CREATE DATABASE` statement must run in autocommit mode (the default transaction management mode) and isn't allowed in an explicit or implicit transaction.

You can use one `CREATE DATABASE` statement to create a database and the files that store the database. SQL Server implements the `CREATE DATABASE` statement by using the following steps:

1. The SQL Server uses a copy of the [model database](https://learn.microsoft.com/en-us/sql/relational-databases/databases/model-database) to initialize the database and its metadata.
1. A service broker GUID is assigned to the database.
1. The Database Engine then fills the rest of the database with empty pages, except for pages that have internal data that records how the space is used in the database.

A maximum of 32,767 databases can be specified on an instance of SQL Server.

Each database has an owner that can perform special activities in the database. The owner is the user that creates the database. The database owner can be changed by using [ALTER AUTHORIZATION](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-authorization-transact-sql).

Some database features depend on features or capabilities present in the file system for full functionality of a database. Some examples of features that depend on file system feature set include:

- `DBCC CHECKDB`
- FileStream
- Online backups using VSS and file snapshots
- Database snapshot creation
- Memory Optimized Data filegroup

## Database files and filegroups

Every database has at least two files, a *primary file* and a *transaction log file*, and at least one filegroup. A maximum of 32,767 files and 32,767 filegroups can be specified for each database.

When you create a database, make the data files as large as possible based on the maximum amount of data you expect in the database.

We recommend that you use a Storage Area Network (SAN), iSCSI-based network, or locally attached disk for the storage of your SQL Server database files, because this configuration optimizes SQL Server performance and reliability.
