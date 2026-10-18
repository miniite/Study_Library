---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/manage_filetables/04_Killing_Open_File_Handles_Associat"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage FileTables - Killing Open File Handles Associated with a FileTable

[← Disabling and Re-enabling the FileTable Namespace at the Table Level](<03_Disabling_and_Re_enabling_the_File.md>) · [FileTable Security →](<05_FileTable_Security.md>) · section 4/6 of [Manage FileTables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Explore common administrative tasks you can use to manage FileTables, and learn about FileTable security, backup, and auditing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables](https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Open handles to the files stored in a FileTable can prevent the exclusive access that is required for certain administrative tasks. To enable urgent tasks, you may have to kill open file handles associated with one or more FileTables.  
  
> **Warning**
>  Killing open file handles may cause users to lose unsaved data. This behavior is consistent with the behavior of the file system itself.  
  
###  <a name="HowToListOpen"></a> How To: Get a List of Open File Handles Associated with a FileTable  
 Query the catalog view [sys.dm_filestream_non_transacted_handles &#40;Transact-SQL&#41;](<../../../07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/sys_dm_filestream_non_transacted_handles_tran.md>).  
  
```sql  
SELECT * FROM sys.dm_filestream_non_transacted_handles;  
GO  
```  
  
###  <a name="HowToKill"></a> How To: Kill Open File Handles Associated with a FileTable  
 Call the stored procedure [sp_kill_filestream_non_transacted_handles &#40;Transact-SQL&#41;](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/filestream_and_filetable_sp_kill_filestream_n.md>) with the appropriate arguments to kill all open file handles in the database or in the FileTable, or to kill a specific handle.  
  
```sql  
USE database_name;  
  
-- Kill all open handles in all the filetables in the database.  
EXEC sp_kill_filestream_non_transacted_handles;  
GO  
  
-- Kill all open handles in a single filetable.  
EXEC sp_kill_filestream_non_transacted_handles @table_name = 'filetable_name';  
GO  
  
-- Kill a single handle.  
EXEC sp_kill_filestream_non_transacted_handles @handle_id = integer_handle_id;  
GO  
```  
  
###  <a name="HowToIdentifyLocks"></a> How to: Identify the Locks Held by FileTables  
 Most locks taken by FileTables correspond to files opened by applications.  
  
 **To identify open files and the associated locks**  
 Join the **request_owner_id** field in the dynamic management view [sys.dm_tran_locks &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-tran-locks-transact-sql) with the **fcb_id** field in [sys.dm_filestream_non_transacted_handles &#40;Transact-SQL&#41;](<../../../07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/sys_dm_filestream_non_transacted_handles_tran.md>). In some cases, the lock does not correspond to a single open file handle.  
  
```sql  
SELECT opened_file_name  
FROM sys.dm_filestream_non_transacted_handles  
WHERE fcb_id IN  
    ( SELECT request_owner_id FROM sys.dm_tran_locks );  
GO  
```
