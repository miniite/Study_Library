---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/create_alter_and_drop_filetables/01_Create_a_FileTable"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-alter-and-drop-filetables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create, alter, or drop a FileTable - Create a FileTable

[← overview](<_index.md>) · [Alter a FileTable →](<02_Alter_a_FileTable.md>) · section 1/3 of [Create, alter, or drop a FileTable](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - In SQL Server, the FileTables feature uses a directory structure to store files. Learn how to create a new FileTable or alter or drop an existing FileTable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-alter-and-drop-filetables](https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-alter-and-drop-filetables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A FileTable is a specialized user table that has a predefined and fixed schema. This schema stores FILESTREAM data, file and directory information, and file attributes. For information about the FileTable schema, see [FileTable Schema](<../filetable_schema.md>).

You can create a new FileTable by using Transact-SQL or SQL Server Management Studio. Since a FileTable has a fixed schema, you don't have to specify a list of columns. The simple syntax for creating a FileTable lets you specify:

- A directory name. In the FileTable folder hierarchy, this table-level directory becomes the child of the database directory specified at the database level, and the parent of the files or directories stored in the table.

- The name of the collation to be used for file names in the `Name` column of the FileTable.
- The names to be used for the 3 primary key and unique constraints that are automatically created.

<a id="HowToCreate"></a>

### Create a FileTable with Transact-SQL

Create a FileTable by calling the [CREATE TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-table-transact-sql) statement with the `AS FILETABLE` option. Since a FileTable has a fixed schema, you don't have to specify a list of columns. You can specify the following settings for the new FileTable:

1. `FILETABLE_DIRECTORY`. Specifies the directory that serves as the root directory for all the files and directories stored in the FileTable. This name should be unique among all the FileTable directory names in the database. Comparison for uniqueness is case-insensitive, regardless of the current collation settings.

   - This value has a data type of **nvarchar(255)** and uses a fixed collation of `Latin1_General_CI_AS_KS_WS`.

   - The directory name that you provide must comply with the requirements of the file system for a valid directory name.

   - This name should be unique among all the FileTable directory names in the database. Comparison for uniqueness is case-insensitive, regardless of the current collation settings.

   - If you don't provide a directory name when you create the FileTable, then the name of the FileTable itself is used as the directory name.

1. `FILETABLE_COLLATE_FILENAME`. Specifies the name of the collation to be applied to the `Name` column in the FileTable.

   1. The specified collation must be **case-insensitive** to comply with Windows file naming semantics.

   1. If you don't provide a value for `FILETABLE_COLLATE_FILENAME`, or you specify `database_default`, the column inherits the collation of the current database. If the current database collation is case-sensitive, an error is raised and the `CREATE TABLE` operation fails.

1. You can also specify the names to be used for the 3 primary key and unique constraints that are automatically created. If you don't provide names, then the system generates names as described later in this article.

   - `FILETABLE_PRIMARY_KEY_CONSTRAINT_NAME`
   - `FILETABLE_STREAMID_UNIQUE_CONSTRAINT_NAME`
   - `FILETABLE_FULLPATH_UNIQUE_CONSTRAINT_NAME`

#### Examples

The following example creates a new FileTable and specifies user-defined values for both `FILETABLE_DIRECTORY` and `FILETABLE_COLLATE_FILENAME`.

```sql
CREATE TABLE DocumentStore AS FILETABLE
WITH (
    FILETABLE_DIRECTORY = 'DocumentTable',
    FILETABLE_COLLATE_FILENAME = database_default
);
GO
```

The following example also creates a new FileTable. Since user-defined values aren't specified, the value of `FILETABLE_DIRECTORY` becomes the name of the FileTable, the value of `FILETABLE_COLLATE_FILENAME` becomes database_default, and the primary key and unique constraints receive system-generated names.

```sql
CREATE TABLE DocumentStore AS FILETABLE;
GO
```

### Create a FileTable with SQL Server Management Studio

In Object Explorer, expand the objects under the selected database, then right-click on the **Tables** folder, and then select **New FileTable**.

This option opens a new script window, which contains a Transact-SQL script template that you can customize and run to create a FileTable. Use the **Specify Values for Template Parameters** option on the **Query** menu to customize the script easily.

<a id="ReqCreate"></a>

### Requirements and restrictions for creating a FileTable

- You can't alter an existing table to convert it into a FileTable.

- The parent directory previously specified at the database level must have a non-null value. For information about specifying the database-level directory, see [Enable the prerequisites for FileTable](<../enable_the_prerequisites_for_filetable/_index.md>).

- A FileTable requires a valid FILESTREAM filegroup, since a FileTable contains a FILESTREAM column. You can optionally specify a valid FILESTREAM filegroup as part of the `CREATE TABLE` command for creating a FileTable. If you don't specify a filegroup, then the FileTable uses the default FILESTREAM filegroup for the database. If the database doesn't have a FILESTREAM filegroup, then an error is raised.

- You can't create a table constraint as part of a `CREATE TABLE`...`AS FILETABLE` statement. However you can add the constraint later by using an `ALTER TABLE` statement.

- You can't create a FileTable in the `tempdb` database or in any of the other system databases.

- You can't create a FileTable as a temporary table.

<a id="BasicsAlter"></a>
