---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_compatibility_with_other_sql_serve/01_SQL_Server_Integration_Services_SS"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM compatibility with other SQL Server features - SQL Server Integration Services (SSIS)

[← overview](<_index.md>) · [Replication →](<02_Replication.md>) · section 1/3 of [FILESTREAM compatibility with other SQL Server features](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - FILESTREAM stores data in the file system. Read about guidelines, limitations, and tips to keep in mind when using FILESTREAM with various SQL Server features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-compatibility-with-other-sql-server-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server Integration Services (SSIS) handles FILESTREAM data in the data flow like any other BLOB data by using the DT_IMAGE SSIS data type.  
  
 You can use the Import Column transformation to load files from the file system into a FILESTREAM column. You can also use the Export Column transformation to extract files from a FILESTREAM column to another location in the file system.

## Distributed Queries and Linked Servers

You can work with FILESTREAM data through distributed queries and linked servers by treating it as **varbinary(max)** data. You cannot use the FILESTREAM **PathName()** function in distributed queries that use a four-part name, even when the name refers to the local server. However you can use **PathName()** in the inner query of a pass-through query that uses **OPENQUERY()**.

## Encryption

FILESTREAM data is not encrypted even when transparent data encryption is enabled.

## Database Snapshots

SQL Server does not support [database snapshots](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-snapshots-sql-server) for FILESTREAM filegroups. If a FILESTREAM filegroup is included in a CREATE DATABASE ON clause, the statement will fail and an error will be raised.  
  
 When you are using FILESTREAM, you can create database snapshots of standard (non-FILESTREAM) filegroups. The FILESTREAM filegroups are marked as offline for those database snapshots.  
  
 A SELECT statement that is executed on a FILESTREAM table in a database snapshot must not include a FILESTREAM column; otherwise, the following error message will be returned:  
  
 `Could not continue scan with NOLOCK due to data movement.`
