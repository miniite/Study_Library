---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_sql_server/01_When_to_Use_FILESTREAM_FILESTREAM"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM (SQL Server) - When to Use FILESTREAM + FILESTREAM Storage

[← overview](<_index.md>) · [Access BLOB Data with Transact-SQL and File System Streaming Access →](<02_Access_BLOB_Data_with_Transact_SQL.md>) · section 1/4 of [FILESTREAM (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about FILESTREAM, a SQL Server feature that stores data in the file system. Read about how it stores, secures, and provides access to data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## When to Use FILESTREAM

In SQL Server, BLOBs can be standard **varbinary(max)** data that stores the data in tables, or FILESTREAM **varbinary(max)** objects that store the data in the file system. The size and use of the data determines whether you should use database storage or file system storage. If the following conditions are true, you should consider using FILESTREAM:

- Objects that are being stored are, on average, larger than 1 MB.
- Fast read access is important.
- You're developing applications that use a middle tier for application logic.

For smaller objects, storing **varbinary(max)** BLOBs in the database often provides better streaming performance.

FILESTREAM storage is implemented as a **varbinary(max)** column in which the data is stored as BLOBs in the file system. The sizes of the BLOBs are limited only by the volume size of the file system. The standard **varbinary(max)** limitation of 2-GB file sizes doesn't apply to BLOBs that are stored in the file system.

To specify that a column should store data on the file system, specify the FILESTREAM attribute on a **varbinary(max)** column. This attribute causes the Database Engine to store all data for that column on the file system, but not in the database file.

FILESTREAM data must be stored in FILESTREAM filegroups. A FILESTREAM filegroup is a special filegroup that contains file system directories instead of the files themselves. These file system directories are called *data containers*. Data containers are the interface between Database Engine storage and file system storage.

When you use FILESTREAM storage, consider the following:

- When a table contains a FILESTREAM column, each row must have a non-null unique row ID.
- Multiple data containers can be added to a FILESTREAM filegroup.
- FILESTREAM data containers can't be nested.
- When you're using failover clustering, the FILESTREAM filegroups must be on shared disk resources.
- FILESTREAM filegroups can be on compressed volumes.

### Integrated Management

Because FILESTREAM is implemented as a **varbinary(max)** column and integrated directly into the Database Engine, most SQL Server management tools and functions work without modification for FILESTREAM data. For example, you can use all backup and recovery models with FILESTREAM data, and the FILESTREAM data is backed up with the structured data in the database. If you don't want to back up FILESTREAM data with relational data, you can use a partial backup to exclude FILESTREAM filegroups.

### Integrated Security

In SQL Server, FILESTREAM data is secured just like other data is secured: by granting permissions at the table or column levels. If a user has permission to the FILESTREAM column in a table, the user can open the associated files.

> **Note**
> Encryption isn't supported on FILESTREAM data.

Only the account under which the SQL Server service account runs is granted permissions to the FILESTREAM container. We recommend that no other account is granted permissions on the data container.

> **Note**
> SQL logins will not work with FILESTREAM containers. Only NTFS or ReFS authentication will work with FILESTREAM containers.

<a id="dual"></a>
