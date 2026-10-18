---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_db_backup_file_snapshots_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-db-backup-file-snapshots-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_db_backup_file_snapshots (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-db-backup-file-snapshots-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - sys.fn_db_backup_file_snapshots (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-db-backup-file-snapshots-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-db-backup-file-snapshots-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions

Returns Azure snapshots associated with the database files. If the specified database isn't found, or if the database files aren't stored in the Microsoft Azure Blob Storage, no rows are returned. Use this system function with the `sys.sp_delete_backup_file_snapshot` system stored procedure to identify and delete orphaned backup snapshots.

For more information, see [File-Snapshot Backups for Database Files in Azure](<../../08_Operations/Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/_index.md>).

![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax

```syntaxsql
sys.fn_db_backup_file_snapshots
   [ ( database_name ) ]
```

## Arguments

#### *database_name*

The name of the database being queried. If `NULL`, this function is executed in the current database scope.

## Table returned

| Column name | Data type | Description |
| --- | --- | --- |
| `file_id` | **int** | The File ID for the database. Not nullable. |
| `snapshot_time` | **nvarchar(260)** | The timestamp of the snapshot as it's returned by the REST API. Returns `NULL` if no snapshot exists. |
| `snapshot_url` | **nvarchar(360)** | The full URL to the file snapshot. Returns `NULL` if no snapshot exists. |

## Permissions

Requires `VIEW DATABASE STATE` permission on the database.

## Related content

- [sp_delete_backup_file_snapshot (Transact-SQL)](<snapshot_backup_sp_delete_backup_file_snapsho.md>)
- [sys.sp_delete_backup (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/snapshot-backup-sp-delete-backup)
