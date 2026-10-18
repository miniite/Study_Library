---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/snapshot_backup_sp_delete_backup_file_snapsho"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/snapshot-backup-sp-delete-backup-file-snapshot"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sp_delete_backup_file_snapshot (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/snapshot-backup-sp-delete-backup-file-snapshot)

<!-- explainer:start -->
> **From Microsoft Learn** - Deletes a specified backup snapshot from the specified database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/snapshot-backup-sp-delete-backup-file-snapshot](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/snapshot-backup-sp-delete-backup-file-snapshot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions

Deletes a specified backup snapshot from the specified database. Use this system stored procedure in conjunction with the `sys.fn_db_backup_file_snapshots` system function to identify and delete orphaned backup snapshots. For more information, see [File-Snapshot Backups for Database Files in Azure](<../../08_Operations/Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/_index.md>).

![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax

```syntaxsql
sys.sp_delete_backup_file_snapshot
    [ @db_name = ] N'database_name'
    , [ @snapshot_url = ] N'<snapshot_url>'
```

## Arguments

> **Important**
> Arguments for extended stored procedures must be entered in the specific order as described in the [Syntax](#syntax) section. If the parameters are entered out of order, an error message occurs.

#### [ @db_name = ] N'*database_name*'

The name of the database containing the snapshot to be deleted, provided as a Unicode string.

#### [ @snapshot_url = ] N'*snapshot_url*'

The URL of the snapshot to be deleted, provided as a Unicode string.

## Permissions

Requires ALTER ANY DATABASE permission.

## Related content

- [sys.fn_db_backup_file_snapshots (Transact-SQL)](<sys_fn_db_backup_file_snapshots_transact_sql.md>)
- [sys.sp_delete_backup (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/snapshot-backup-sp-delete-backup)
