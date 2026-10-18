---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/manage_filetables/02_Disabling_and_Re_enabling_Non_Tran"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage FileTables - Disabling and Re-enabling Non-Transactional Access at the Database Level

[← How To: Get a List of FileTables and Related Objects](<01_How_To_Get_a_List_of_FileTables_an.md>) · [Disabling and Re-enabling the FileTable Namespace at the Table Level →](<03_Disabling_and_Re_enabling_the_File.md>) · section 2/6 of [Manage FileTables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Explore common administrative tasks you can use to manage FileTables, and learn about FileTable security, backup, and auditing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables](https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To acquire the exclusive access that is required for certain administrative tasks, you may have to disable non-transactional access temporarily.  
  
 **Behavior of the ALTER DATABASE statement when changing the level of non-transactional access**  
  
-   When you set non-transactional access to READ_ONLY or OFF, the ALTER DATABASE command does not return control to the user as long as there are open file handles that conflict with the requested operation. The file handles that conflict with this operation include the following:  
  
    -   When you are setting access to **NONE**, all open file handles.  
  
    -   When you are setting access to **READ_ONLY**, all file handles opened for write access.  
  
     For information about killing open file handles, see [Killing Open File Handles Associated with a FileTable](#BasicsKilling) in this topic.  
  
     If the ALTER DATABASE command is canceled or ends with a timeout, then the level of transactional access is not changed.  
  
-   If you call the ALTER DATABASE statement with a WITH \<termination> clause (ROLLBACK AFTER integer [ SECONDS ] | ROLLBACK IMMEDIATE | NO_WAIT), then all open non-transactional file handles are killed.  
  
> **Warning**
>  Killing open file handles may cause users to lose unsaved data. This behavior is consistent with the behavior of the file system itself.  
  
 **Effects of disabling non-transactional access**  
  
 Changing the level of non-transactional access at the database level has the following effects on the FileTable directories under the database-level directory:  
  
-   When you set access to **NONE**, then all the FileTable directories and their contents are no longer accessible or visible.  
  
-   When you set access to **READ_ONLY**, then all the FileTable directories and their contents are also read-only.  
  
 Disabling FILESTREAM at the instance level has the following effects on the database-level directories on that instance, and the FileTable directories under them:  
  
-   None of the database-level directories on the instance are visible if FILESTREAM is disabled at the instance level.  
  
###  <a name="HowToDisable"></a> How To: Disable and Re-enable Non-Transactional Access at the Database Level  
 For more information, see [ALTER DATABASE SET Options &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options).  
  
 **To disable full non-transactional access**  
 Call the **ALTER DATABASE** statement and SET the value of **NON_TRANSACTED_ACCESS** to **READ_ONLY** or **OFF**.  
  
```sql  
-- Disable write access.  
ALTER DATABASE database_name  
SET FILESTREAM ( NON_TRANSACTED_ACCESS = READ_ONLY );  
GO  
  
-- Disable non-transactional access.  
ALTER DATABASE database_name  
SET FILESTREAM ( NON_TRANSACTED_ACCESS = OFF );  
GO  
```  
  
 **To re-enable full non-transactional access**  
 Call the **ALTER DATABASE** statement and SET the value of **NON_TRANSACTED_ACCESS** to **FULL**.  
  
```sql  
ALTER DATABASE database_name  
SET FILESTREAM ( NON_TRANSACTED_ACCESS = FULL );  
GO  
```  
  
###  <a name="visible"></a> How to: Ensure the Visibility of the FileTables in a Database  
 A database-level directory and the FileTable directories under it are visible when all of these conditions are true:  
  
1.  FILESTREAM is enabled at the instance level.  
  
2.  Non-transactional access is enabled at the database level.  
  
3.  A valid directory has been specified at the database level.
