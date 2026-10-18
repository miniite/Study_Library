---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/03_Delete_a_database_file_snapshot_ba"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# File-snapshot backups for database files in Azure - Delete a database file-snapshot backup set

[← Back up the database and log using a file-snapshot backup](<02_Back_up_the_database_and_log_using.md>) · [View database backup file snapshots →](<04_View_database_backup_file_snapshot.md>) · section 3/5 of [File-snapshot backups for database files in Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - SQL Server file-snapshot backup uses Azure snapshots to speed up backups and restores of database files stored in Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To delete a file-snapshot backup set, use the `sys.sp_delete_backup` system stored procedure. Include the database name so the procedure verifies that the backup set is a backup for that database. If you omit the database name, the procedure skips that check and deletes the backup set and its file-snapshots. For more information, see [sp_delete_backup](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/snapshot-backup-sp-delete-backup).

> **Warning**
> If you delete a file-snapshot backup set another way, for example, from the Azure portal or the Azure Storage node in SQL Server Management Studio's Object Explorer, the file-snapshots stay behind. Those tools only remove the backup file, which holds the pointers to the file-snapshots. To find leftover file-snapshots, use the `sys.fn_db_backup_file_snapshots` system function, and then delete each one with the `sys.sp_delete_backup_file_snapshot` system stored procedure.

The following example deletes a file-snapshot backup set, including its backup file and every file-snapshot in the set.

```sql
EXECUTE sys.sp_delete_backup
    'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2025.bak',
    'AdventureWorks2025';
GO
```
