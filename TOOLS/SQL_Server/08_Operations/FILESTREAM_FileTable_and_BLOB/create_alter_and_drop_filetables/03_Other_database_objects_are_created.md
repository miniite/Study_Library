---
id: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB/create_alter_and_drop_filetables/03_Other_database_objects_are_created"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/FILESTREAM_FileTable_and_BLOB"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-alter-and-drop-filetables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create, alter, or drop a FileTable - Other database objects are created when you create a FileTable

[← Alter a FileTable](<02_Alter_a_FileTable.md>) · [overview ↑](<_index.md>) · section 3/3 of [Create, alter, or drop a FileTable](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - In SQL Server, the FileTables feature uses a directory structure to store files. Learn how to create a new FileTable or alter or drop an existing FileTable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-alter-and-drop-filetables](https://learn.microsoft.com/en-us/sql/relational-databases/blob/create-alter-and-drop-filetables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a new FileTable, some system-defined indexes and constraints are also created. You can't alter or drop these objects; they disappear only when the FileTable itself is dropped. To see the list of these objects, query the catalog view [sys.filetable_system_defined_objects](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_filetable_system_defined_objects_transact.md>).

```sql
--View all objects for all filetables, unsorted
SELECT *
FROM sys.filetable_system_defined_objects;
GO

--View sorted list with friendly names
SELECT OBJECT_NAME(parent_object_id) AS 'FileTable',
       OBJECT_NAME(object_id) AS 'System-defined Object'
FROM sys.filetable_system_defined_objects
ORDER BY FileTable, 'System-defined Object';
GO
```

### Indexes that are created when you create a new FileTable

When you create a new FileTable, the following system-defined indexes are also created:

| Columns | Index type | Clustered |
| --- | --- | --- |
| `[path_locator] ASC` | Primary Key | No |
| `[parent_path_locator] ASC, [name] ASC` | Unique | No |
| `[stream_id] ASC` | Unique | No |

### Constraints that are created when you create a new FileTable

When you create a new FileTable, the following system-defined constraints are also created:

| Constraints | Enforces |
| --- | --- |
| Default constraints on the following columns:<br /><br />`creation_time`<br />`is_archive`<br />`is_directory`<br />`is_hidden`<br />`is_offline`<br />`is_readonly`<br />`is_system`<br />`is_temporary`<br />`last_access_time`<br />`last_write_time`<br />`path_locator`<br />`stream_id` | The system-defined default constraints enforce default values for the specified columns. |
| Check constraints | The system-defined check constraints enforce the following requirements:<br /><br />Valid filenames.<br />Valid file attributes.<br />Parent object must be a directory.<br />Namespace hierarchy is locked during file manipulation. |

### Naming convention for the system-defined constraints

The system-defined constraints described previously, are named in the format `<constraintType>_<tablename>[_<columnname>]_<uniquifier>` where:

- `<constraint_type> is CK (check constraint), DF (default constraint), FK (foreign key), PK (primary key), or UQ (unique constraint).

- `<uniquifier>` is a system-generated string to make the name unique. This string might contain the FileTable name and a unique identifier.

## Related content

- [Manage FileTables](<../manage_filetables/_index.md>)
