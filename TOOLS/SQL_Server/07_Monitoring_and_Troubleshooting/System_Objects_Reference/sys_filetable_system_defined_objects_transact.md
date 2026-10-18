---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_filetable_system_defined_objects_transact"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-filetable-system-defined-objects-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.filetable_system_defined_objects (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-filetable-system-defined-objects-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - sys.filetable_system_defined_objects (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-filetable-system-defined-objects-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-filetable-system-defined-objects-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Displays a list of the system-defined objects that are related to FileTables. Contains one row for each system-defined object.  
  
 When you create a FileTable, related objects such as constraints and indexes are created at the same time. You cannot alter or drop these objects; they disappear only when the FileTable itself is dropped.  
  
 For more information about FileTables, see [FileTables &#40;SQL Server&#41;](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filetables_sql_server.md>).  
  
|Column|Data type|Description|  
|------------|---------------|-----------------|  
|**object_id**|**int**|Object ID of the system-defined object related to a FileTable.<br /><br /> References the object in **sys.objects**.|  
|**parent_object_id**|**int**|Object ID of the parent FileTable.<br /><br /> References the object in **sys.objects**.|  
  
## Related content

- [Create, alter, or drop a FileTable](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/create_alter_and_drop_filetables/_index.md>)
- [Manage FileTables](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/manage_filetables/_index.md>)
