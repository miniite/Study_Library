---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/filestream_and_filetable_sp_filestream_force"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-sp-filestream-force-garbage-collection"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.sp_filestream_force_garbage_collection (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-sp-filestream-force-garbage-collection)

<!-- explainer:start -->
> **From Microsoft Learn** - Forces the FILESTREAM garbage collector to run, deleting any unneeded FILESTREAM files.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-sp-filestream-force-garbage-collection](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/filestream-and-filetable-sp-filestream-force-garbage-collection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Forces the FILESTREAM garbage collector (GC) to run, deleting any unneeded FILESTREAM files.

A FILESTREAM container can't be removed until all the deleted files within it are cleaned up by the GC. The FILESTREAM GC runs automatically. However, if you need to remove a container before the GC has run, you can use `sp_filestream_force_garbage_collection` to run the GC manually.

![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax

```syntaxsql
sys.sp_filestream_force_garbage_collection
    [ [ @dbname = ] N'dbname' ]
    [ , [ @filename = ] N'filename' ]
[ ; ]
```

## Arguments

#### [ @dbname = ] N'*dbname*'

Signifies the name of the database to run the GC on.

*@dbname* is **sysname**. If not specified, current database is assumed.

#### [ @filename = ] N'*filename*'

Specifies the logical name of the FILESTREAM container to run the GC on. *@filename* is optional. If no logical filename is specified, the GC cleans all FILESTREAM containers in the specified database.

## Return code values

| Value | Description |
| --- | --- |
| `0` | Operation success |
| `1` | Operation failure |

## Result set

| Value | Description |
| --- | --- |
| `file_name` | Indicates the FILESTREAM container name |
| `num_collected_items` | Indicates the number of FILESTREAM items (files or directories) that have been garbage collected (deleted) in this container. |
| `num_marked_for_collection_items` | Indicates the number of FILESTREAM items (files or directories) that have been marked for GC in this container. These items haven't been deleted yet, but might be eligible for deletion following the GC phase. |
| `num_unprocessed_items` | Indicates the number of eligible FILESTREAM items (files or directories) that weren't processed for GC in this FILESTREAM container. Items might be unprocessed for various reasons, including:<br /><br />- Files that need to be pinned down because a log backup or checkpoint hasn't been taken.<br /><br />- Files in the FULL or BULK_LOGGED recovery model.<br /><br />- There's a long-running active transaction.<br /><br />- The replication log reader job hasn't run. See the white paper [FILESTREAM Storage in SQL Server 2008](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2008/hh461480(v=msdn.10)) for more information. |
| `last_collected_xact_seqno` | Returns the last corresponding log sequence number (LSN) up to which the files have been garbage collected for the specified FILESTREAM container. |

## Remarks

Explicitly runs the FILESTREAM garbage collection task to completion on the requested database (and FILESTREAM container). The GC process removes files that are no longer needed. The time needed for this operation to complete depends on the size of the FILESTREAM data in that database or container, and the amount of DML activity that recently occurred on the FILESTREAM data. Though this operation can be run with the database online, this might affect the performance of the database during its run due to various I/O activities done by the GC process.

> **Note**
> It's recommended that this operation be run only when necessary and outside usual operation hours.

Multiple invocations of this stored procedure can be run simultaneously only on separate containers or separate databases.

Owing to two-phase operations, the stored procedure should be run twice to actually delete underlying FILESTREAM files.

Garbage collection relies on log truncation. Therefore, if files were deleted recently on a database using the full recovery model, they are garbage-collected only after a log backup of those transaction log portions is taken, and the log portion is marked inactive. On a database using the simple recovery model, a log truncation occurs after a `CHECKPOINT` has been issued against the database.

## Permissions

Requires membership in the **db_owner** database role.

## Examples

The following examples run the GC for FILESTREAM containers in the `fsdb` database.

### A. Specify no container

```sql
USE fsdb;
GO

EXECUTE sp_filestream_force_garbage_collection @dbname = N'fsdb';
```

### B. Specify a container

```sql
USE fsdb;
GO

EXECUTE sp_filestream_force_garbage_collection
    @dbname = N'fsdb',
    @filename = N'FSContainer';
```

## Related content

- [FILESTREAM (SQL Server)](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filestream_sql_server/_index.md>)
- [FileTables (SQL Server)](<../../08_Operations/FILESTREAM_FileTable_and_BLOB/filetables_sql_server.md>)
- [FILESTREAM and FileTable dynamic management views (Transact-SQL)](<../Dynamic_Management_Views/filestream_and_filetable_dynamic_management_v.md>)
- [FILESTREAM and FileTable catalog views (Transact-SQL)](<filestream_and_filetable_catalog_views_transa.md>)
- [sys.sp_kill_filestream_non_transacted_handles (Transact-SQL)](<filestream_and_filetable_sp_kill_filestream_n.md>)
