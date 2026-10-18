---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/enable_the_prerequisites_for_filetable/03_Specify_a_directory_for_FileTables"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-the-prerequisites-for-filetable"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable the prerequisites for FileTable - Specify a directory for FileTables at the database level

[← Enable nontransactional access at the database level](<02_Enable_nontransactional_access_at.md>) · [overview ↑](<_index.md>) · section 3/3 of [Enable the prerequisites for FileTable](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - To use FileTables, first turn on FILESTREAM, specify a directory, and set certain options and access levels. Learn how to meet all prerequisites.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-the-prerequisites-for-filetable](https://learn.microsoft.com/en-us/sql/relational-databases/blob/enable-the-prerequisites-for-filetable); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you enable nontransactional access to files at the database level, you can optionally provide a directory name at the same time with the `DIRECTORY_NAME` option. If you don't provide a directory name when you enable nontransactional access, then you have to provide it later before you can create FileTables in the database.

In the FileTable folder hierarchy, this database-level directory becomes the child of the share name specified for FILESTREAM at the instance level, and the parent of the FileTables created in the database. For more information, see [Work with Directories and Paths in FileTables](<../work_with_directories_and_paths_in_filetables.md>).

### <a id="HowToDirectory"></a> Specify a directory for FileTables at the database Level

The name that you specify must be unique across the instance for database-level directories.

#### Specify a directory for FileTables with Transact-SQL

When you **create a new database**, call the [CREATE DATABASE (SQL Server Transact-SQL)](<../../Installation_and_Configuration/create_database_transact_sql/_index.md>) statement with the `DIRECTORY_NAME` FILESTREAM option.

```sql
CREATE DATABASE database_name
  WITH FILESTREAM ( NON_TRANSACTED_ACCESS = FULL, DIRECTORY_NAME = N'directory_name' );
GO
```

When you **alter an existing database**, call the [ALTER DATABASE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql) statement with the `DIRECTORY_NAME` FILESTREAM option. When you use these options to change the directory name, the database must be exclusively locked, with no open file handles.

```sql
ALTER DATABASE database_name
    SET FILESTREAM ( NON_TRANSACTED_ACCESS = FULL, DIRECTORY_NAME = N'directory_name' );
GO
```

When you **attach a database**, call the [CREATE DATABASE (SQL Server Transact-SQL)](<../../Installation_and_Configuration/create_database_transact_sql/_index.md>) statement with the `FOR ATTACH` option and with the `DIRECTORY_NAME` FILESTREAM option.

```sql
CREATE DATABASE database_name
    FOR ATTACH WITH FILESTREAM ( DIRECTORY_NAME = N'directory_name' );
GO
```

When you **restore a database**, call the [RESTORE (Transact-SQL)](<../../Backup_and_Restore/restore_statements_transact_sql/_index.md>) statement with the `DIRECTORY_NAME` FILESTREAM option.

```sql
RESTORE DATABASE database_name
    WITH FILESTREAM ( DIRECTORY_NAME = N'directory_name' );
GO
```

#### Specify a directory for FileTables with SQL Server Management Studio

You can specify a directory name in the **FILESTREAM Directory Name** field of the **Options** page of the **Database Properties** dialog box. For more information about this dialog box, see [Database Properties (Options Page)](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-properties-options-page).

### <a id="viewnames"></a> View existing directory names for the instance

To view the list of existing directory names for the instance, query the catalog view [sys.database_filestream_options (Transact-SQL)](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_database_filestream_options_transact_sql.md>) and check the `filestream_database_directory_name` column.

```sql
SELECT DB_NAME ( database_id ), directory_name
    FROM sys.database_filestream_options;
GO
```

### <a id="ReqDirectory"></a> Requirements and restrictions for the database-level directory

- Setting the `DIRECTORY_NAME` is optional when you call `CREATE DATABASE` or `ALTER DATABASE`. If you don't specify a value for `DIRECTORY_NAME`, then the directory name remains null. However you can't create FileTables in the database until you specify a value for `DIRECTORY_NAME` at the database level.

- The directory name that you provide must comply with the requirements of the file system for a valid directory name.

- When the database contains FileTables, you can't set the `DIRECTORY_NAME` back to a null value.

- When you attach or restore a database, the operation fails if the new database has a value for `DIRECTORY_NAME` that already exists in the target instance. Specify a unique value for `DIRECTORY_NAME` when you call `CREATE DATABASE FOR ATTACH` or `RESTORE DATABASE`.

- When you upgrade an existing database, the value of `DIRECTORY_NAME` is null.

- When you enable or disable nontransactional access at the database level, the operation doesn't check whether the directory name has been specified, or whether it is unique.

- When you drop a database that was enabled for FileTables, the database-level directory and all the directory structures of all the FileTables under it are removed.
