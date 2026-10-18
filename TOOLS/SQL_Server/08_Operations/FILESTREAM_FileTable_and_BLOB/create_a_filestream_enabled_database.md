---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/create_a_filestream_enabled_database"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-a-filestream-enabled-database"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a FILESTREAM-Enabled Database

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-a-filestream-enabled-database)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a database to support FILESTREAM by using the CONTAINS FILESTREAM clause when you create or alter the database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-a-filestream-enabled-database](https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-a-filestream-enabled-database); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  This topic shows how to create a database that supports FILESTREAM. Because FILESTREAM uses a special type of filegroup, when you create the database, you must specify the CONTAINS FILESTREAM clause for at least one filegroup.  
  
 A FILESTREAM filegroup can contain more than one file. For a code example that demonstrates how to create a FILESTREAM filegroup that contains multiple files, see [CREATE DATABASE &#40;SQL Server Transact-SQL&#41;](<../Installation_and_Configuration/create_database_transact_sql/_index.md>).  
  
### To create a FILESTREAM-enabled database  
  
1.  In SQL Server Management Studio, click **New Query** to display the Query Editor.  
  
2.  Copy the Transact-SQL code from the following example into the Query Editor. This Transact-SQL code creates a FILESTREAM-enabled database called Archive.  
  
    > **Note**
    >  For this script, the directory C:\Data must exist.  
  
3.  To build the database, click **Execute**.  

## Example  
 The following code example creates a database that is named `Archive`. The database contains three filegroups: `PRIMARY`, `Arch1`, and `FileStreamGroup1`. `PRIMARY` and `Arch1` are regular filegroups that cannot contain FILESTREAM data. `FileStreamGroup1` is the `FILESTREAM` filegroup.  
  
 :::code language="sql" source="codesnippet/tsql/create-a-filestream-enab_1.sql":::
  
 For a `FILESTREAM` filegroup, `FILENAME` refers to a path. The path up to the last folder must exist, and the last folder must not exist. In this example, `c:\data` must exist. However, the `filestream1` subfolder cannot exist when you execute the `CREATE DATABASE` statement. For more information about the syntax, see [CREATE DATABASE &#40;SQL Server Transact-SQL&#41;](<../Installation_and_Configuration/create_database_transact_sql/_index.md>).  
  
 After you run the previous example, a filestream.hdr file and an $FSLOG folder appears in the c:\Data\filestream1 folder. The filestream.hdr file is a header file for the FILESTREAM container.  
  
> **Important**
>  The filestream.hdr file is an important system file. It contains FILESTREAM header information. Do not remove or modify this file.  
  
 For existing databases, you can use the [ALTER DATABASE](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql) statement to add a FILESTREAM filegroup.  
  
## Related content

- [CREATE DATABASE](<../Installation_and_Configuration/create_database_transact_sql/_index.md>)
- [ALTER DATABASE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql)
