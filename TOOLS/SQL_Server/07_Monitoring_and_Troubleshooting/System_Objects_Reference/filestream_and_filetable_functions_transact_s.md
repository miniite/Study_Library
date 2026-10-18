---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/filestream_and_filetable_functions_transact_s"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/filestream-and-filetable-functions-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM and FileTable Functions (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/filestream-and-filetable-functions-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - FILESTREAM and FileTable Functions (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/filestream-and-filetable-functions-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/filestream-and-filetable-functions-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This section describes the system functions related to the FILESTREAM and FileTable features.

- [FileTableRootPath (Transact-SQL)](<filetablerootpath_transact_sql.md>)

  Returns the root-level UNC path for a specific FileTable or for the current database.

- [GetFileNamespacePath (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/getfilenamespacepath-transact-sql)

  Returns the UNC path for a file or directory in a FileTable.

- [GetPathLocator (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/getpathlocator-transact-sql)

  Returns the path locator ID value for the specified file or directory in a FileTable.

- [PathName (Transact-SQL)](<pathname_transact_sql.md>)

  Returns the path of a FILESTREAM binary large object (BLOB).

## Related content

- [FileTables (SQL Server)](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filetables_sql_server.md>)
