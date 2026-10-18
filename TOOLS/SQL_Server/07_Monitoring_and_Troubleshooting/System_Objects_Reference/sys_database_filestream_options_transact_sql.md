---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_database_filestream_options_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-filestream-options-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.database_filestream_options (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-filestream-options-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - sys.database_filestream_options (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-filestream-options-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-filestream-options-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Displays information about the level of non-transactional access to FILESTREAM data in FileTables that is enabled. Contains one row for each database in the SQL Server instance.  
  
 For more information about FileTables, see [FileTables &#40;SQL Server&#41;](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filetables_sql_server.md>).  
  
  
|Column|Type|Description|  
|------------|----------|-----------------|  
|**database_id**|**int**|The ID of the database. This value is unique within the SQL Server instance.|  
|**directory_name**|**nvarchar(255)**|The database-level directory for all FileTable namespaces.|  
|**non_transacted_access**|**tinyint**|The level of non-transactional access to FILESTREAM data that is enabled. The level of access is set by the NON_TRANSACTED_ACCESS option of the **CREATE DATABASE** or **ALTER DATABASE** statement.<br /><br /> This setting has one of the following values:<br /><br /> 0 - Not enabled. This is the default value. This level is set by providing the value **OFF** for the **NON_TRANSACTED_ACCESS** option.<br /><br /> 1 - Read-only access. This level is set by providing the value **READ_ONLY** for the **NON_TRANSACTED_ACCESS** option.<br /><br /> 3 - Full access. This level is set by providing the value **FULL** for the **NON_TRANSACTED_ACCESS** option.<br /><br /> 5 - In transition to READONLY<br /><br /> 6 - In transition to OFF|  
|**non_transacted_access_desc**|**nvarchar(60)**|The description of the level of non-transactional access identified in non_transacted_access.<br /><br /> This setting has one of the following values:<br /><br /> NONE - This is the default value.<br /><br /> READ_ONLY<br /><br /> FULL<br /><br /> IN_TRANSITION_TO_READ_ONLY<br /><br /> IN_TRANSITION_TO_OFF|  
  
## Related content

- [Enable the prerequisites for FileTable](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/enable_the_prerequisites_for_filetable/_index.md>)
