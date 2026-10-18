---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/manage_filetables/03_Disabling_and_Re_enabling_the_File"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage FileTables - Disabling and Re-enabling the FileTable Namespace at the Table Level

[← Disabling and Re-enabling Non-Transactional Access at the Database Level](<02_Disabling_and_Re_enabling_Non_Tran.md>) · [Killing Open File Handles Associated with a FileTable →](<04_Killing_Open_File_Handles_Associat.md>) · section 3/6 of [Manage FileTables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Explore common administrative tasks you can use to manage FileTables, and learn about FileTable security, backup, and auditing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables](https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Disabling the FileTable namespace disables all the system-defined constraints and triggers that were created with the FileTable. This is useful in cases where a FileTable has to be reorganized on a large scale by using Transact-SQL operations without incurring the expense of enforcing FileTable semantics. However these operations can leave the FileTable in an inconsistent state, and can prevent the re-enabling of the FileTable namespace.  
  
 Disabling a FileTable namespace has the following results:  
  
-   FileTable columns and data are not physically dropped from the table.  
  
-   The FileTable directory and the files and directories that it contains disappear from the file system and are not available for file i/o access.  
  
-   System-defined FileTable columns cannot be dropped and recreated; otherwise, however, they behave like ordinary columns for DML operations.  
  
-   Open file handles prevent the FileTable constraints from being disabled, since this operation requires a schema lock on the table.  
  
-   Enforcement of all the FileTable semantics, including system-defined constraints and triggers, stops after the FileTable namespace is disabled.  
  
 Re-enabling a FileTable namespace has the following results:  
  
-   The FileTable is checked for consistency. If inconsistencies are found, then an error is raised and the FileTable remains disabled; otherwise, the FileTable is re-enabled.  
  
-   The enforcement of FileTable semantics, including system-defined constraints and triggers, is restored.  
  
-   The FileTable directory and the files and directories that it contains become visible in the file system and become available for file i/o access.  
  
###  <a name="HowToEnableNS"></a> How To: Disable and Re-enable the FileTable Namespace at the Table Level  
 Call the ALTER TABLE statement with the **{ ENABLE | DISABLE } FILETABLE_NAMESPACE** option.  
  
 **To disable the FileTable namespace**  
 ```sql  
ALTER TABLE filetable_name  
DISABLE FILETABLE_NAMESPACE;  
GO  
```  
  
 **To re-enable the FileTable namespace**  
 ```sql  
ALTER TABLE filetable_name  
ENABLE FILETABLE_NAMESPACE;  
GO  
```
