---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_ddl_functions_stored_procedures_an"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-ddl-functions-stored-procedures-and-views"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FILESTREAM, functions, stored procedures, and views

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-ddl-functions-stored-procedures-and-views)

<!-- explainer:start -->
> **From Microsoft Learn** - FILESTREAM works with specific Transact-SQL statements, APIs, functions, stored procedures, and views. Learn which statements and objects support FILESTREAM.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-ddl-functions-stored-procedures-and-views](https://learn.microsoft.com/en-us/sql/relational-databases/blob/filestream-ddl-functions-stored-procedures-and-views); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  Lists the Transact-SQL statements and the SQL Server database objects that support FILESTREAM.  
  
 For the list of database objects that support the FileTable feature, see [FileTable DDL, Functions, Stored Procedures, and Views](<filetable_ddl_functions_stored_procedures_and.md>).  
  
##  <a name="ddl"></a> Transact-SQL Data Definition Language (DDL) Statements  
  
-   [CREATE DATABASE &#40;SQL Server Transact-SQL&#41;](<../Installation_and_Configuration/create_database_transact_sql/_index.md>)  
  
-   [ALTER DATABASE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql)  
  
-   [CREATE TABLE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql)  
  
-   [ALTER TABLE &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql)  
  
-   [CREATE INDEX &#40;Transact-SQL&#41;](<../../02_Indexing/Index_DDL_Reference/create_index_transact_sql/_index.md>)  
  
-   [DROP INDEX &#40;Transact-SQL&#41;](<../../02_Indexing/Index_DDL_Reference/drop_index_transact_sql/_index.md>)
  
##  <a name="func"></a> System Functions  
  
-   [GET_FILESTREAM_TRANSACTION_CONTEXT &#40;Transact-SQL&#41;](<get_filestream_transaction_context_transact_s.md>)  
  
-   [PathName &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/pathname_transact_sql.md>)  
  
##  <a name="proc"></a> System Stored Procedures  
  
-   [sp_configure &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-configure-transact-sql)  
  
-   [sp_filestream_force_garbage_collection &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/filestream_and_filetable_sp_filestream_force.md>)  
  
##  <a name="cat"></a> System Views - Catalog Views  
  
-   [sys.database_filestream_options &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_database_filestream_options_transact_sql.md>)  
  
##  <a name="dmv"></a> System Views - Dynamic Management Views  
  
-   [sys.dm_filestream_file_io_handles &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/sys_dm_filestream_file_io_handles_transact_sq.md>)  
  
-   [sys.dm_filestream_file_io_requests &#40;Transact-SQL&#41;](<../../07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/sys_dm_filestream_file_io_requests_transact_s.md>)  
  
##  <a name="api"></a> Programming APIs  
  
-   [Access FILESTREAM Data with OpenSqlFilestream](<access_filestream_data_with_opensqlfilestream.md>)  
  
-   [Managed API - SqlFileStream Class](https://learn.microsoft.com/en-us/dotnet/api/system.data.sqltypes.sqlfilestream)
