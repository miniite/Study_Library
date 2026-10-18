---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/filestream_and_filetable_system_stored_proced"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-system-stored-procedures"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM and FileTable system stored procedures (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-system-stored-procedures)

<!-- explainer:start -->
> **From Microsoft Learn** - FILESTREAM and FileTable System stored procedures (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-system-stored-procedures](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-system-stored-procedures); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This section describes the system stored procedures to the FileTable and FILESTREAM feature.

## FILESTREAM and FileTable system stored procedures

- [sp_filestream_force_garbage_collection (Transact-SQL)](<filestream_and_filetable_sp_filestream_force.md>)

  Forces the FILESTREAM garbage collector to run, deleting any unneeded FILESTREAM files.

- [sp_kill_filestream_non_transacted_handles (Transact-SQL)](<filestream_and_filetable_sp_kill_filestream_n.md>)

  Closes non-transactional file handles to FileTable data.

## Related content

- [FILESTREAM (SQL Server)](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_sql_server/_index.md>)
- [FileTables (SQL Server)](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filetables_sql_server.md>)
- [FILESTREAM and FileTable dynamic management views (Transact-SQL)](<../Dynamic_Management_Views/filestream_and_filetable_dynamic_management_v.md>)
- [FILESTREAM and FileTable catalog views (Transact-SQL)](<filestream_and_filetable_catalog_views_transa.md>)
