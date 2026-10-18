---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/manage_filetables/06_Backup_and_FileTables"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage FileTables - Backup and FileTables

[← FileTable Security](<05_FileTable_Security.md>) · [overview ↑](<_index.md>) · section 6/6 of [Manage FileTables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Explore common administrative tasks you can use to manage FileTables, and learn about FileTable security, backup, and auditing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables](https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use SQL Server to back up a FileTable, the FILESTREAM data is backed up with the structured data in the database. If you do not want to back up FILESTREAM data with relational data, you can use a partial backup to exclude FILESTREAM filegroups.  
  
 **Transactional Consistency of FileTable Backups**  
  
 Many administrative tools and operations, (including backup, log backup, and transactional replication) read transactionally consistent data by reading the transaction logs. At this time, they read any FILESTREAM data updated as part of a transaction. When non-transactional access is not enabled at the database level, these tools and operations work with full transactional consistency.  
  
 However, when full non-transactional access is enabled, then a FileTable could contain data that was updated more recently (through a non-transactional update) than the transaction that the tool or process is reading from the transaction log. This means that a "point in time" restore operation to a specific transaction may contain FILESTREAM data that is more recent than that transaction. This is the expected behavior when non-transactional updates are allowed on FileTables.

## SQL Server Profiler and FileTables

SQL Server Profiler can capture the Windows File Open and File Close operations in trace output for files that are stored in a FileTable.

## Auditing and FileTables

FileTable can be audited just like any other table. However, Win32 access patterns are not set based operations. A single action in the file system translates into multiple Transact-SQL DML operations. For example, opening a file in Microsoft Word translates into multiple open/close/create/rename/delete operations and corresponding Transact-SQL DML activities. This results in verbose audit records where it is hard to correlate records between file system actions and corresponding Transact-SQL DML audit records.

## DBCC and FileTables

You can use DBCC CHECKCONSTRAINTS to validate the constraints on a FileTable including system-defined constraints.

## Related content

- [FileTable compatibility with other SQL Server features](<../filetable_compatibility_with_other_sql_server/_index.md>)
- [FileTable DDL, functions, stored procedures, and views](<../filetable_ddl_functions_stored_procedures_and.md>)
