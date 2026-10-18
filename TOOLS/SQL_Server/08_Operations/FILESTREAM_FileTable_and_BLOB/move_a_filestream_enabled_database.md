---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/move_a_filestream_enabled_database"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/move-a-filestream-enabled-database"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Move a FILESTREAM-enabled database

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/move-a-filestream-enabled-database)

<!-- explainer:start -->
> **From Microsoft Learn** - Discover how to move a FILESTREAM-enabled database. See which Transact-SQL scripts to use in the Query Editor of SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/move-a-filestream-enabled-database](https://learn.microsoft.com/en-us/sql/relational-databases/blob/move-a-filestream-enabled-database); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  This article shows how to move a FILESTREAM-enabled database.  
  
> **Note**
>  The examples in this topic require the `Archive` database that is created in [Create a FILESTREAM-Enabled Database](<create_a_filestream_enabled_database.md>).  
  
### To move a FILESTREAM-enabled database  
  
1.  In SQL Server Management Studio, select **New Query** to open the Query Editor.  
  
2.  Copy the following Transact-SQL script into the Query Editor, and then select **Execute**. This script displays the location of the physical database files that the FILESTREAM database uses.  
  
    ```sql  
    USE [Archive] 
    GO  
    SELECT type_desc, name, physical_name from sys.database_files;
    ```  
  
3.  Copy the following Transact-SQL script into the Query Editor, and then select **Execute**. This code takes the `Archive` database offline.  
  
    ```sql  
    USE [master]
    EXEC sp_detach_db [Archive];
    GO  
    ```  
  
4.  Create the folder `C:\moved_location`, and then move the files and folders that are listed in step 2 into it.  
  
5.  Copy the following Transact-SQL script into the Query Editor, and then select **Execute**. This script sets the `Archive` database online.  
  
    ```sql  
    CREATE DATABASE [Archive] ON  
    PRIMARY ( NAME = Arch1,  
        FILENAME = 'c:\moved_location\archdat1.mdf'),  
    FILEGROUP FileStreamGroup1 CONTAINS FILESTREAM( NAME = Arch3,  
        FILENAME = 'c:\moved_location\filestream1')  
    LOG ON  ( NAME = Archlog1,  
        FILENAME = 'c:\moved_location\archlog1.ldf')  
    FOR ATTACH;
    GO  
    ```  
  
 
## Related content

- [Attach a Database](https://learn.microsoft.com/en-us/sql/relational-databases/databases/attach-a-database)
- [Detach a database](https://learn.microsoft.com/en-us/sql/relational-databases/databases/detach-a-database)
- [Database detach and attach (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-detach-and-attach-sql-server)
- [CREATE DATABASE](<../Installation_and_Configuration/create_database_transact_sql/_index.md>)
- [Configure file system permissions for Database Engine access](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-file-system-permissions-for-database-engine-access)
- [Manage Metadata When Making a Database Available on Another Server](https://learn.microsoft.com/en-us/sql/relational-databases/databases/manage-metadata-when-making-a-database-available-on-another-server)
- [ALTER DATABASE (Transact-SQL) compatibility level](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level)
