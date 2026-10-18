---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_xe_file_target_read_file_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_xe_file_target_read_file (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Table returned →](<02_Table_returned.md>) · section 1/5 of [sys.fn_xe_file_target_read_file (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - The sys.fn_xe_file_target_read_file system function reads files created by the Extended Events asynchronous file target.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-xe-file-target-read-file-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
sys.fn_xe_file_target_read_file ( path , mdpath , initial_file_name , initial_offset )
```

#### *path*

The path to the files to read. *path* is **nvarchar(260)** with no default.

- When used with files in the local file system, *path* must include the name of an event session log file. The file name can contain `*` as a wildcard to read data from multiple files.

- When used with blobs in an Azure Storage container, *path* is an HTTP URL constructed by the concatenation of two parts:

  1. The path to an Azure Storage storage container, followed by a slash (`/`).

  1. A common prefix for the names of blobs in the container that should be read. To read a single blob, use the full name of the blob.

  For example, using `https://<storage-account-name>.blob.core.windows.net/container-name>/xe_session` as *path* retrieves data from all blobs with names starting with `xe_session`, and regardless of the remainder of the blob name including the extension. Wildcards can't be specified.

#### *mdpath*

The path to the metadata file that corresponds to the file or files specified by the *path* argument. *mdpath* is **nvarchar(260)** with no default.

In SQL Server 2012 (11.x) and later versions, you don't need this parameter. It's retained for backward compatibility, for log files generated in previous versions of SQL Server. In SQL Server 2016 (13.x) and later versions, this parameter can be given as `NULL`, as `.xem` files are no longer used.

#### *initial_file_name*

The first file to read from *path*. *initial_file_name* is **nvarchar(260)** with no default. If `NULL` is specified as the argument, all the files found in *path* are read.

The file name must be a value returned in the result set of a `sys.fn_xe_file_target_read_file` function call with the same *path*.

#### *initial_offset*

When an [event_file](<../../Extended_Events/targets_for_extended_events_in_sql_server/_index.md>) target writes events to an XEL file, it writes one memory buffer at a time. A buffer typically contains multiple events. The `file_offset` column in the result set of `sys.fn_xe_file_target_read_file` represents the byte offset of a buffer within an XEL file. Consequently, multiple events in the result set commonly have the same offset.

Use the *initial_offset* argument to specify the last buffer you read. When you specify this argument, the `sys.fn_xe_file_target_read_file` function skips all events in the buffer specified by the offset and the previous buffers, and returns only the events in the following buffers. In this way, you can read the contents of an XEL file incrementally at the buffer granularity.

*initial_offset* is **bigint**. If you specify `NULL` as the argument, the function reads the entire file.

> **Note**
> *initial_file_name* and *initial_offset* are paired arguments. If you specify a value for either argument, you must specify a value for the other argument.
