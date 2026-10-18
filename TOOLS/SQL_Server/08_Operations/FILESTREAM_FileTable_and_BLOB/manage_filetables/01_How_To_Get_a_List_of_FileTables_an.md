---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/manage_filetables/01_How_To_Get_a_List_of_FileTables_an"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage FileTables - How To: Get a List of FileTables and Related Objects

[← overview](<_index.md>) · [Disabling and Re-enabling Non-Transactional Access at the Database Level →](<02_Disabling_and_Re_enabling_Non_Tran.md>) · section 1/6 of [Manage FileTables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Explore common administrative tasks you can use to manage FileTables, and learn about FileTable security, backup, and auditing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables](https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To get a list of FileTables, query one of the following catalog views:  
  
-   [sys.filetables &#40;Transact-SQL&#41;](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_filetables_transact_sql.md>)  
  
-   [sys.tables &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-tables-transact-sql) (Check the value of the **is_filetable** column.)  
  
```sql  
SELECT * FROM sys.filetables;  
GO  
  
SELECT * FROM sys.tables WHERE is_filetable = 1;  
GO  
```  
  
 To get a list of the system-defined objects that were created when the associated FileTables were created, query the catalog view [sys.filetable_system_defined_objects &#40;Transact-SQL&#41;](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_filetable_system_defined_objects_transact.md>).  
  
```sql  
SELECT object_id, OBJECT_NAME(object_id) AS 'Object Name'  
FROM sys.filetable_system_defined_objects;  
GO  
```
