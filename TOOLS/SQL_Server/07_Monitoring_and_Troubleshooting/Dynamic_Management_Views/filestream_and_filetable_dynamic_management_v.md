---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/filestream_and_filetable_dynamic_management_v"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Dynamic_Management_Views"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/filestream-and-filetable-dynamic-management-views-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM and FileTable dynamic management views (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/filestream-and-filetable-dynamic-management-views-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - FILESTREAM and FileTable Dynamic Management Views (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/filestream-and-filetable-dynamic-management-views-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/filestream-and-filetable-dynamic-management-views-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This section describes the dynamic management views related to the FILESTREAM and FileTable features.

## FILESTREAM dynamic management views and functions

- [sys.dm_filestream_file_io_handles (Transact-SQL)](<sys_dm_filestream_file_io_handles_transact_sq.md>)

  Displays the currently open transactional file handles.

- [sys.dm_filestream_file_io_requests (Transact-SQL)](<sys_dm_filestream_file_io_requests_transact_s.md>)

  Displays current file input and file output requests.

## FileTable dynamic management views and functions

- [sys.dm_filestream_non_transacted_handles (Transact-SQL)](<sys_dm_filestream_non_transacted_handles_tran.md>)

  Displays the currently open non-transactional file handles to FileTable data.

## Related content

- [FILESTREAM (SQL Server)](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_sql_server/_index.md>)
- [FileTables (SQL Server)](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filetables_sql_server.md>)
- [FILESTREAM and FileTable catalog views (Transact-SQL)](<../System_Objects_Reference/filestream_and_filetable_catalog_views_transa.md>)
- [FILESTREAM and FileTable system stored procedures (Transact-SQL)](<../System_Objects_Reference/filestream_and_filetable_system_stored_proced.md>)
