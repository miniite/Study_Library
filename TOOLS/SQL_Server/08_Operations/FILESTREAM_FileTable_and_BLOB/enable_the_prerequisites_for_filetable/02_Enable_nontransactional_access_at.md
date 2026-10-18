---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/enable_the_prerequisites_for_filetable/02_Enable_nontransactional_access_at"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-the-prerequisites-for-filetable"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable the prerequisites for FileTable - Enable nontransactional access at the database level

[← Enabling prerequisites for FileTable + Enabling FILESTREAM at the instance level](<01_Enabling_prerequisites_for_FileTab.md>) · [Specify a directory for FileTables at the database level →](<03_Specify_a_directory_for_FileTables.md>) · section 2/3 of [Enable the prerequisites for FileTable](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - To use FileTables, first turn on FILESTREAM, specify a directory, and set certain options and access levels. Learn how to meet all prerequisites.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-the-prerequisites-for-filetable](https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-the-prerequisites-for-filetable); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

FileTables let Windows applications obtain a Windows file handle to FILESTREAM data without requiring a transaction. To allow this nontransactional access to files stored in SQL Server, you have to specify the desired level of nontransactional access at the database level for each database that will contain FileTables.

### <a id="HowToCheckAccess"></a> Check whether nontransactional access is enabled on databases

Query the catalog view [sys.database_filestream_options (Transact-SQL)](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_database_filestream_options_transact_sql.md>) and check the `non_transacted_access` and `non_transacted_access_desc` columns.

```sql
SELECT DB_NAME(database_id), non_transacted_access, non_transacted_access_desc
    FROM sys.database_filestream_options;
GO
```

### <a id="HowToNTAccess"></a> Enable nontransactional access at the database level

The available levels of nontransactional access are FULL, READ_ONLY, and OFF.

#### Specify the level of nontransactional access with Transact-SQL

When you **create a new database**, call the [CREATE DATABASE (SQL Server Transact-SQL)](<../../Installation_and_Configuration/create_database_transact_sql/_index.md>) statement with the `NON_TRANSACTED_ACCESS` FILESTREAM option.

```sql
CREATE DATABASE database_name
  WITH FILESTREAM ( NON_TRANSACTED_ACCESS = FULL, DIRECTORY_NAME = N'directory_name' );
```

When you **alter an existing database**, call the [ALTER DATABASE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql) statement with the `NON_TRANSACTED_ACCESS` FILESTREAM option.

```sql
ALTER DATABASE database_name
  SET FILESTREAM ( NON_TRANSACTED_ACCESS = FULL, DIRECTORY_NAME = N'directory_name' );
```

#### Specify the level of nontransactional access with SQL Server Management Studio

You can specify the level of nontransactional access in the **FILESTREAM Non-transacted Access** field of the **Options** page of the **Database Properties** dialog box. For more information about this dialog box, see [Database Properties (Options Page)](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-properties-options-page).
