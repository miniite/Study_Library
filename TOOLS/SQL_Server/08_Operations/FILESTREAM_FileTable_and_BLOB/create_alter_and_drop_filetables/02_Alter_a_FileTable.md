---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/create_alter_and_drop_filetables/02_Alter_a_FileTable"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-alter-and-drop-filetables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create, alter, or drop a FileTable - Alter a FileTable

[← Create a FileTable](<01_Create_a_FileTable.md>) · [Other database objects are created when you create a FileTable →](<03_Other_database_objects_are_created.md>) · section 2/3 of [Create, alter, or drop a FileTable](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - In SQL Server, the FileTables feature uses a directory structure to store files. Learn how to create a new FileTable or alter or drop an existing FileTable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-alter-and-drop-filetables](https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-alter-and-drop-filetables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Since a FileTable has a predefined and fixed schema, you can't add or change its columns. However, you can add custom indexes, triggers, constraints, and other options to a FileTable.

For information about using the `ALTER TABLE` statement to enable or disable the FileTable namespace, including the system-defined constraints, see [Manage FileTables](<../manage_filetables/_index.md>).

<a id="HowToChange"></a>

### Change the Directory for a FileTable by Using Transact-SQL

Call the `ALTER TABLE` statement and provide a valid new value for the `SET` option for `FILETABLE_DIRECTORY`.

#### Example

```sql
ALTER TABLE filetable_name SET (FILETABLE_DIRECTORY = N'directory_name');
GO
```

### Change the Directory for a FileTable by Using SQL Server Management Studio

In Object Explorer, right-click on the FileTable and select **Properties** to open the **Table Properties** dialog box. On the **FileTable** page, enter a new value for **FileTable directory name**.

<a id="ReqAlter"></a>

### Requirements and restrictions for altering a FileTable

- You can't alter the value of `FILETABLE_COLLATE_FILENAME`.

- You can't change, drop, or disable the system-defined columns of a FileTable.

- You can't add new user columns, computed columns, or persisted computed columns to a FileTable.

<a id="BasicsDrop"></a>

## Drop a FileTable

You can drop a FileTable by using the ordinary syntax for the [DROP TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-table-transact-sql) statement.

When you drop a FileTable, the following objects are also dropped:

- All the columns of the FileTable and all the objects associated with the table, such as indexes, constraints, and triggers, are also dropped.

- The FileTable directory and the subdirectories that it contained disappear from the FILESTREAM file and directory hierarchy of the database.

The `DROP TABLE` command fails if there are open file handles in the FileTable's file namespace. For information about closing open handles, see [Manage FileTables](<../manage_filetables/_index.md>).

<a id="BasicsOtherObjects"></a>
