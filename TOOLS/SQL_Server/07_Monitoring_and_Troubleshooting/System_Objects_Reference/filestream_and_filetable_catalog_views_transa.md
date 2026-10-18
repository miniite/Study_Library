---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/filestream_and_filetable_catalog_views_transa"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/filestream-and-filetable-catalog-views-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM and FileTable catalog views (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/filestream-and-filetable-catalog-views-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - FILESTREAM and FileTable Catalog Views (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/filestream-and-filetable-catalog-views-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/filestream-and-filetable-catalog-views-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This section describes the catalog views related to the FileTable feature.

## FILESTREAM and FileTable catalog views

- [sys.database_filestream_options (Transact-SQL)](<sys_database_filestream_options_transact_sql.md>)

  Displays information about the level of non-transactional access to FILESTREAM data in FileTables that is enabled. Contains one row for each database in the SQL Server instance.

- [sys.filetable_system_defined_objects (Transact-SQL)](<sys_filetable_system_defined_objects_transact.md>)

  Displays a list of the system-defined objects that are related to FileTables. Contains one row for each system-defined object.

- [sys.filetables (Transact-SQL)](<sys_filetables_transact_sql.md>)

  Returns a row for each FileTable. Inherits from `sys.tables`.

## Related content

- [FILESTREAM (SQL Server)](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_sql_server/_index.md>)
- [FileTables (SQL Server)](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filetables_sql_server.md>)
- [FILESTREAM and FileTable dynamic management views (Transact-SQL)](<../Dynamic_Management_Views/filestream_and_filetable_dynamic_management_v.md>)
- [FILESTREAM and FileTable system stored procedures (Transact-SQL)](<filestream_and_filetable_system_stored_proced.md>)
