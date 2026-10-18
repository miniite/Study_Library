---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_filetables_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-filetables-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.filetables (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-filetables-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - sys.filetables (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-filetables-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-filetables-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Returns a row for each FileTable in SQL Server. For more information about FileTables, see [FileTables &#40;SQL Server&#41;](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filetables_sql_server.md>).    
  
|Column name|Data type|Description|  
|-----------------|---------------|-----------------|  
|**object_id**||Object identification number. Is unique within a database.<br /><br /> For more information, [sys.objects &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-objects-transact-sql).|  
|**is_enabled**|**bit**|1 = FileTable is in 'enabled' state.|  
|**directory_name**|**varchar(255)**|Name of the root directory for a FileTable.|  
|**filename_collation_id**||Is the collation identifier defined for the FileTable|  
|**filename_collation_name**||Is the collation name defined for the FileTable.|  
  
## Related content

- [Manage FileTables](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/manage_filetables/_index.md>)
- [FileTables (SQL Server)](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filetables_sql_server.md>)
