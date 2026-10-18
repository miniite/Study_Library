---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/05_Delete_an_individual_database_back"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# File-snapshot backups for database files in Azure - Delete an individual database backup file snapshot

[← View database backup file snapshots](<04_View_database_backup_file_snapshot.md>) · [overview ↑](<_index.md>) · section 5/5 of [File-snapshot backups for database files in Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - SQL Server file-snapshot backup uses Azure snapshots to speed up backups and restores of database files stored in Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To delete an individual backup file snapshot of a database base blob, use the `sys.sp_delete_backup_file_snapshot` system stored procedure. Use it mainly to clean up orphaned file snapshots that remain when a process other than `sys.sp_delete_backup` deletes the backup file. For more information, see [sp_delete_backup_file_snapshot](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/snapshot_backup_sp_delete_backup_file_snapsho.md>).

> **Warning**
> Deleting an individual file snapshot that belongs to a file snapshot backup set invalidates the backup set.

The following example deletes a backup file snapshot. You can get the URL from `sys.fn_db_backup_file_snapshots`.

```sql
EXECUTE sys.sp_delete_backup_file_snapshot
    N'AdventureWorks2025',
    N'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2025Data.mdf?snapshot=2026-05-29T21:31:31.6502195Z';
GO
```

## Related content

- [Tutorial: Use Azure Blob Storage with SQL Server](<../../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/_index.md>)
