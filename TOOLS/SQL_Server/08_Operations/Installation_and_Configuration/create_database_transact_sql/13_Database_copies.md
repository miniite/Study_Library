---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/13_Database_copies"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Database copies

[← Remarks](<12_Remarks.md>) · [Examples →](<14_Examples.md>) · section 13/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** Single and pooled databases only.

Copying a database using the `CREATE DATABASE` statement is an asynchronous operation. Therefore, a connection to the SQL Database server isn't needed for the full duration of the copy process. The `CREATE DATABASE` statement returns control to the user after the entry in `sys.databases` is created but before the database copy operation is complete. In other words, the `CREATE DATABASE` statement returns successfully when the database copy is still in progress.

- Monitoring the copy process on an SQL Database server: Query the `percentage_complete` or `replication_state_desc` columns in the [dm_database_copies](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-database-copies-azure-sql-database) or the `state` column in the `sys.databases` view. The [sys.dm_operation_status](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-operation-status-azure-sql-database) view can be used as well as it returns the status of database operations including database copy.

When the copy process completes successfully, the destination database is transactionally consistent with the source database.

The following syntax and semantic rules apply to your use of the `AS COPY OF` argument:

- The source server name and the server name for the copy target might be the same or different. When they are the same, this parameter is optional and the server context of the current session is used by default.
- The source and destination database names must be specified, unique, and comply with the SQL Server rules for identifiers. For more information, see [Database identifiers](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-identifiers).
- The `CREATE DATABASE` statement must be executed within the context of the `master` database of the SQL Database server where the new database will be created.
- After the copying completes, the destination database must be managed as an independent database. You can execute the `ALTER DATABASE` and `DROP DATABASE` statements against the new database independently of the source database. You can also copy the new database to another new database.
- The source database might continue to be accessed while the database copy is in progress.

For more information, see [Copy a transactionally consistent copy of a database in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/database-copy).

> **Important**
> By default, the database copy is created with the same backup storage redundancy as that of the source database.

## Permissions

To create a database, the login must be one of the following principals:

- The server-level principal login
- The Microsoft Entra administrator for the [logical server in Azure](https://learn.microsoft.com/en-us/azure/azure-sql/database/logical-servers)
- A login that is a member of the `dbmanager` database role

**Additional requirements for using `CREATE DATABASE ... AS COPY OF` syntax:** The login executing the statement on the local server must also be at least the `db_owner` on the source server. If the login is based on SQL Server authentication, the login executing the statement on the local server must have a matching login on the source SQL Database server, with an identical name and password.
