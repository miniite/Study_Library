---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/09_Related_content"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Related content

[← Examples](<08_Examples.md>) · [Syntax →](<10_Syntax.md>) · section 9/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [ALTER DATABASE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql)
- [Database detach and attach (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-detach-and-attach-sql-server)
- [DROP DATABASE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-database-transact-sql)
- [EVENTDATA (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/eventdata-transact-sql)
- [ALTER AUTHORIZATION (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-authorization-transact-sql)
- [sys.sp_detach_db (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-detach-db-transact-sql)
- [sys.sp_removedbreplication (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-removedbreplication-transact-sql)
- [Database snapshots (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-snapshots-sql-server)
- [Move database files](https://learn.microsoft.com/en-us/sql/relational-databases/databases/move-database-files)
- [Databases](https://learn.microsoft.com/en-us/sql/relational-databases/databases/databases)
- [Binary Large Object (Blob) Data (SQL Server)](<../../FILESTREAM_FileTable_and_BLOB/binary_large_object_blob_data_sql_server.md>)

    :::column:::
        [SQL Server](<_index.md>)
    :::column-end:::
    :::column:::
        ***\* SQL Database \****
    :::column-end:::
    :::column:::
        [SQL Managed Instance](<_index.md>)
    :::column-end:::
    :::column:::
        [Azure Synapse<br />Analytics](<_index.md>)
    :::column-end:::

## SQL Database



## Overview

In Azure SQL Database, this statement can be used with an Azure SQL server to create a single database or a database in an elastic pool. With this statement, you specify the database name, collation, maximum size, edition, service objective, and, if applicable, the elastic pool for the new database. It can also be used to create the database in an elastic pool. Additionally, it can be used to create a copy of the database on another SQL Database server.
