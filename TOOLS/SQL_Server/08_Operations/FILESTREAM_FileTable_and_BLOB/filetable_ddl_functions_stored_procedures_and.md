---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filetable_ddl_functions_stored_procedures_and"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-ddl-functions-stored-procedures-and-views"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FileTable DDL, functions, stored procedures, and views

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-ddl-functions-stored-procedures-and-views)

<!-- explainer:start -->
> **From Microsoft Learn** - FileTable DDL, functions, stored procedures, and views
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-ddl-functions-stored-procedures-and-views](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filetable-ddl-functions-stored-procedures-and-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  Lists the Transact-SQL statements and the SQL Server database objects that have been added or changed to support the FileTable feature in SQL Server.  
  
 The Status column in the following tables indicates whether the item is new in SQL Server 2012 (11.x), or was present in previous versions of SQL Server but has been changed in SQL Server 2012 (11.x) to support semantic search.  
  
 For the list of statements and database objects that support FILESTREAM, see [FILESTREAM DDL, Functions, Stored Procedures, and Views](<filestream_ddl_functions_stored_procedures_an.md>).  
  
##  <a name="ddl"></a> Transact-SQL Data Definition Language (DDL) Statements  
  
|Object|Status|More Information|  
|------------|------------|----------------------|  
|[ALTER DATABASE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql)<br /><br /> [ALTER DATABASE SET Options &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options)|Changed|[Enable the Prerequisites for FileTable](<enable_the_prerequisites_for_filetable/_index.md>)<br /><br /> [Manage FileTables](<manage_filetables/_index.md>)|  
|[ALTER TABLE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql)|Changed|[Create, Alter, and Drop FileTables](<create_alter_and_drop_filetables/_index.md>)<br /><br /> [Manage FileTables](<manage_filetables/_index.md>)|  
|[CREATE DATABASE &#40;SQL Server Transact-SQL&#41;](<../Installation_and_Configuration/create_database_transact_sql/_index.md>)|Changed|[Enable the Prerequisites for FileTable](<enable_the_prerequisites_for_filetable/_index.md>)|  
|[CREATE TABLE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql)|Changed|[Create, Alter, and Drop FileTables](<create_alter_and_drop_filetables/_index.md>)|  
|[RESTORE &#40;Transact-SQL&#41;](<../Backup_and_Restore/restore_statements_transact_sql/_index.md>)<br /><br /> [RESTORE Arguments &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-arguments-transact-sql)|Changed||  
  
##  <a name="func"></a> Functions  
  
|Object|Status|More Information|  
|------------|------------|----------------------|  
|[FileTableRootPath &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/filetablerootpath_transact_sql.md>)|**Added**|[Work with Directories and Paths in FileTables](<work_with_directories_and_paths_in_filetables.md>)|  
|[GetFileNamespacePath &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/getfilenamespacepath-transact-sql)|**Added**|[Work with Directories and Paths in FileTables](<work_with_directories_and_paths_in_filetables.md>)|  
|[GetPathLocator &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/getpathlocator-transact-sql)|**Added**|[Work with Directories and Paths in FileTables](<work_with_directories_and_paths_in_filetables.md>)|  
  
##  <a name="sproc"></a> Stored Procedures  
  
|Object|Status|More Information|  
|------------|------------|----------------------|  
|[sp_kill_filestream_non_transacted_handles &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/filestream_and_filetable_sp_kill_filestream_n.md>)|**Added**|[Manage FileTables](<manage_filetables/_index.md>)|  
  
##  <a name="cv"></a> Catalog Views  
  
|Object|Status|More Information|  
|------------|------------|----------------------|  
|[sys.database_filestream_options &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_database_filestream_options_transact_sql.md>)|**Added**|[Enable the Prerequisites for FileTable](<enable_the_prerequisites_for_filetable/_index.md>)|  
|[sys.filetable_system_defined_objects &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_filetable_system_defined_objects_transact.md>)|**Added**|[Create, Alter, and Drop FileTables](<create_alter_and_drop_filetables/_index.md>)<br /><br /> [Manage FileTables](<manage_filetables/_index.md>)|  
|[sys.filetables &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_filetables_transact_sql.md>)|**Added**|[Manage FileTables](<manage_filetables/_index.md>)|  
|[sys.tables &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-tables-transact-sql)|Changed|[Manage FileTables](<manage_filetables/_index.md>)|  
  
##  <a name="dmv"></a> Dynamic Management Views  
  
|Object|Status|More Information|  
|------------|------------|----------------------|  
|[sys.dm_filestream_non_transacted_handles &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/sys_dm_filestream_non_transacted_handles_tran.md>)|**Added**|[Manage FileTables](<manage_filetables/_index.md>)|  
  
## Related content

- [Manage FileTables](<manage_filetables/_index.md>)
