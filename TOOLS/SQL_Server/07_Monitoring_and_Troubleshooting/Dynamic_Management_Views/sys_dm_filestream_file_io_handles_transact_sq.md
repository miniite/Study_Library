---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/sys_dm_filestream_file_io_handles_transact_sq"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Dynamic_Management_Views"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-filestream-file-io-handles-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.dm_filestream_file_io_handles (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-filestream-file-io-handles-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - sys.dm_filestream_file_io_handles (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-filestream-file-io-handles-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-filestream-file-io-handles-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Displays the file handles that the Namespace Owner (NSO) knows about. `sys.dm_filestream_file_io_handles` displays FILESTREAM handles that a client got using `OpenSqlFilestream`.

| Column | Type | Description |
| --- | --- | --- |
| `handle_context_address` | **varbinary(8)** | Shows the address of the internal NSO structure associated with the client's handle. Nullable. |
| `creation_request_id` | **int** | Shows a field from the `REQ_PRE_CREATE` I/O request used to create this handle. Not nullable. |
| `creation_irp_id` | **int** | Shows a field from the `REQ_PRE_CREATE` I/O request used to create this handle. Not nullable. |
| `handle_id` | **int** | Shows the unique ID of this handle that is assigned by the driver. Not nullable. |
| `creation_client_thread_id` | **varbinary(8)** | Shows a field from the `REQ_PRE_CREATE` I/O request used to create this handle. Nullable. |
| `creation_client_process_id` | **varbinary(8)** | Shows a field from the `REQ_PRE_CREATE` I/O request used to create this handle. Nullable. |
| `filestream_transaction_id` | **varbinary(128)** | Shows the ID of the transaction associated with the given handle. This is the value returned by the     `get_filestream_transaction_context` function. Use this field to join to the `sys.dm_filestream_file_io_requests` view. Nullable. |
| `access_type` | **nvarchar(60)** | Not nullable. |
| `logical_path` | **nvarchar(256)** | Shows the logical pathname of the file that this handle opened. This is the same pathname that is returned by the `.PathName` method of **varbinary(max)** FILESTREAM. Nullable. |
| `physical_path` | **nvarchar(256)** | Shows the actual NTFS pathname of the file. This is the same pathname returned by the `.PhysicalPathName` method of the **varbinary**(**max**) FILESTREAM. Enabled by trace flag 5556. Nullable. |

## Permissions

For SQL Server 2019 (15.x) and previous versions, requires VIEW SERVER STATE permission on the server.

For SQL Server 2022 (16.x) and later versions, requires VIEW SERVER PERFORMANCE STATE permission on the server.

## Related content

- [FILESTREAM and FileTable dynamic management views (Transact-SQL)](<filestream_and_filetable_dynamic_management_v.md>)
