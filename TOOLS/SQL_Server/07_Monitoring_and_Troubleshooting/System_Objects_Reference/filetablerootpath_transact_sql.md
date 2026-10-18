---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/filetablerootpath_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/filetablerootpath-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# FileTableRootPath (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/filetablerootpath-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - FileTableRootPath (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/filetablerootpath-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/filetablerootpath-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  Returns the root-level UNC path for a specific FileTable or for the current database.  
  
## Syntax  
  
```  
  
FileTableRootPath ( [ '[schema_name.]FileTable_name' ], @option )  
```  
  
## Arguments  
 *FileTable_name*  
 The name of the FileTable. *FileTable_name* is of type **nvarchar**. This is an optional parameter. The default value is the current database. Specifying *schema_name* is also optional. You can pass NULL for *FileTable_name* to use the default parameter value  
  
 *\@option*  
 An integer expression that defines how the server component of the path should be formatted. *\@option* can have one of the following values:  
  
|Value|Description|  
|-----------|-----------------|  
|**0**|Returns the server name converted to NetBIOS format, for example:<br /><br /> `\\SERVERNAME\MSSQLSERVER\MyDocumentDatabase`<br /><br /> This is the default value.|  
|**1**|Returns the server name without conversion, for example:<br /><br /> `\\ServerName\MSSQLSERVER\MyDocumentDatabase`|  
|**2**|Returns the complete server path, for example:<br /><br /> `\\ServerName.MyDomain.com\MSSQLSERVER\MyDocumentDatabase`|  
  
## Return Type  
 **nvarchar(4000)**  
  
 When the database belongs to an Always On availability group, then the **FileTableRootPath** function returns the virtual network name (VNN) instead of the computer name.  
  
## General Remarks  
 The **FileTableRootPath** function returns NULL when one of the following conditions is true:  
  
-   The value of *FileTable_name* is not valid.  
  
-   The caller does not have sufficient permission to reference the specified table or the current database.  
  
-   The FILESTREAM option of *database_directory* is not set for the current database.  
  
 For more information, see [Work with Directories and Paths in FileTables](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/work_with_directories_and_paths_in_filetables.md>).  
  
## Best Practices  
 To keep code and applications independent of the current computer and database, avoid writing code that relies on absolute file paths. Instead, get the complete path for a file at run time by using the **FileTableRootPath** and **GetFileNamespacePath** functions together, as shown in the following example. By default, the **GetFileNamespacePath** function returns the relative path of the file under the root path for the database.  
  
```sql  
USE MyDocumentDatabase;  
  
@root varchar(100)  
SELECT @root = FileTableRootPath();  
@fullPath = varchar(1000);  
  
SELECT @fullPath = @root + file_stream.GetFileNamespacePath()  
FROM DocumentStore  
WHERE Name = N'document.docx';  
```  
  
## Security  
  
### Permissions  
 The **FileTableRootPath** function requires:  
  
-   SELECT permission on the FileTable to get the root path of a specific FileTable.  
  
-   **db_datareader** or higher permission to get the root path for the current database.  
  
## Examples  
 The following examples show how to call the **FileTableRootPath** function.  
  
```  
USE MyDocumentDatabase;  
-- returns "\\MYSERVER\MSSQLSERVER\MyDocumentDatabase"  
SELECT FileTableRootPath();  
  
-- returns "\\MYSERVER\MSSQLSERVER\MyDocumentDatabase\MyFileTable"  
SELECT FileTableRootPath(N'dbo.MyFileTable');  
  
-- returns "\\MYSERVER\MSSQLSERVER\MyDocumentDatabase\MyFileTable"  
SELECT FileTableRootPath(N'MyFileTable');  
```  
  
## Related content

- [Work with directories and paths in FileTables](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/work_with_directories_and_paths_in_filetables.md>)
