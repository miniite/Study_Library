---
id: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration/create_database_transact_sql/07_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Installation_and_Configuration"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE - Permissions

[← The model database and creating new databases](<06_The_model_database_and_creating_ne.md>) · [Examples →](<08_Examples.md>) · section 7/20 of [CREATE DATABASE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/20)** - Create database syntax for SQL Server and all SQL Database Engine platforms.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Requires `CREATE DATABASE`, `CREATE ANY DATABASE`, or `ALTER ANY DATABASE` permission.

To maintain control over disk use on an instance of SQL Server, permission to create databases is typically limited to a few logins.

The following example provides the permission to create a database to the database user `Fay`.

```sql
USE master;
GO

GRANT CREATE DATABASE TO [Fay];
GO
```

### Permissions on data and log files

In SQL Server, certain permissions are set on the data and log files of each database. The following permissions are set whenever the following operations are applied to a database:

- Attached
- Backed up
- Created
- Detached
- Modified to add a new file
- Restored

The permissions prevent the files from being accidentally tampered with if they reside in a directory that has open permissions.

> **Note**
> Microsoft SQL Server 2005 Express edition doesn't set data and log file permissions.
