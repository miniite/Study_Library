---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/filestream_and_filetable_sp_kill_filestream_n"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-sp-kill-filestream-non-transacted-handles"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_kill_filestream_non_transacted_handles (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-sp-kill-filestream-non-transacted-handles)

<!-- explainer:start -->
> **From Microsoft Learn** - Closes nontransactional file handles to FileTable data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-sp-kill-filestream-non-transacted-handles](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-sp-kill-filestream-non-transacted-handles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Closes nontransactional file handles to FileTable data.

![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax

```syntaxsql
sys.sp_kill_filestream_non_transacted_handles
    [ [ @table_name = ] N'table_name' ]
    [ , [ @handle_id = ] handle_id ]
[ ; ]
```

## Arguments

#### [ @table_name = ] N'*table_name*'

The name of the table in which to close nontransactional handles.

You can pass *@table_name* without *@handle_id* to close all open nontransactional handles for the FileTable.

You can pass `NULL` for the value of *@table_name* to close all open nontransactional handles for all FileTables in the current database. `NULL` is the default value.

#### [ @handle_id = ] *handle_id*

The optional ID of the individual handle to be closed. You can get the *@handle_id* from the [sys.dm_filestream_non_transacted_handles](<../Dynamic_Management_Views/sys_dm_filestream_non_transacted_handles_tran.md>) dynamic management view. Each ID is unique in a SQL Server instance. If you specify *@handle_id*, then you also have to provide a value for *@table_name*.

You can pass `NULL` for the value of *@handle_id* to close all open nontransactional handles for the FileTable specified by *@table_name*. `NULL` is the default value.

## Return code values

`0` (success) or `1` (failure).

## Result set

None.

## Remarks

The *handle_id* required by `sp_kill_filestream_non_transacted_handles` isn't related to the `session_id` or unit of work that is used in other `kill` commands.

For more information, see [Manage FileTables](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/manage_filetables/_index.md>).

## Metadata

For information about open nontransactional file handles, query the dynamic management view [sys.dm_filestream_non_transacted_handles](<../Dynamic_Management_Views/sys_dm_filestream_non_transacted_handles_tran.md>).

## Permissions

You must have VIEW DATABASE STATE permission to get file handles from the `sys.dm_filestream_non_transacted_handles` dynamic management view and to run `sp_kill_filestream_non_transacted_handles`.

## Examples

The following examples show how to call `sp_kill_filestream_non_transacted_handles` to close nontransactional file handles for FileTable data.

```sql
-- Close all open handles in the current database.
sp_kill_filestream_non_transacted_handles;

-- Close all open handles in myFileTable.
sp_kill_filestream_non_transacted_handles @table_name = 'myFileTable';

-- Close a specific handle in myFileTable.
sp_kill_filestream_non_transacted_handles @table_name = 'myFileTable', @handle_id = 0xFFFAAADD;
```

The following example shows how to use a script to get a *handle_id* and close it.

```sql
DECLARE @handle_id AS VARBINARY (16);
DECLARE @table_name AS SYSNAME;

SELECT TOP 1 @handle_id = handle_id,
    @table_name = Object_name(table_id)
FROM sys.dm_FILESTREAM_non_transacted_handles;

EXECUTE sp_kill_filestream_non_transacted_handles
    @dbname,
    @table_name,
    @handle_id;
GO
```

## Related content

- [Manage FileTables](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/manage_filetables/_index.md>)
- [FILESTREAM and FileTable dynamic management views (Transact-SQL)](<../Dynamic_Management_Views/filestream_and_filetable_dynamic_management_v.md>)
- [FILESTREAM and FileTable catalog views (Transact-SQL)](<filestream_and_filetable_catalog_views_transa.md>)
- [sys.sp_filestream_force_garbage_collection (Transact-SQL)](<filestream_and_filetable_sp_filestream_force.md>)
