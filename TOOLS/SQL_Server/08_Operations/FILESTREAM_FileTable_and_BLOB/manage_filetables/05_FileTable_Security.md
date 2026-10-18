---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/manage_filetables/05_FileTable_Security"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage FileTables - FileTable Security

[← Killing Open File Handles Associated with a FileTable](<04_Killing_Open_File_Handles_Associat.md>) · [Backup and FileTables →](<06_Backup_and_FileTables.md>) · section 5/6 of [Manage FileTables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Explore common administrative tasks you can use to manage FileTables, and learn about FileTable security, backup, and auditing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables](https://learn.microsoft.com/en-us/sql/relational-databases/blob/manage-filetables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The files and directories stored in FileTables are secured by SQL Server security only. Table and column-based security is enforced for file system access as well as Transact-SQL access. Windows file system security APIs and ACL settings are not supported.  
  
 The security and access permissions that are applicable to FILESTREAM filegroups and containers also apply to FileTables, since the file data is stored as a FILESTREAM column in the FileTable.  
  
 **FileTable Security and Transact-SQL Access**  
 Transact-SQL access to data in FileTables is secured in the same way as any other table. Appropriate table and column-level security checks are done for every operation that accesses or changes the data.  
  
 **FileTable Security and File System Access**  
 File system APIs require appropriate SQL Server permissions on the entire row in the FileTable (that is, table-level permission) to open a handle to a file or directory stored in the FileTable. If the user does not have the appropriate SQL Server permission on any column in the FileTable, then file system access is denied.
