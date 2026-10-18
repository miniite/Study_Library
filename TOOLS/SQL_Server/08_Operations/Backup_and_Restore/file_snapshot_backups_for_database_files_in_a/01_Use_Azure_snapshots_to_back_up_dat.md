---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/01_Use_Azure_snapshots_to_back_up_dat"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# File-snapshot backups for database files in Azure - Use Azure snapshots to back up database files stored in Azure

[← overview](<_index.md>) · [Back up the database and log using a file-snapshot backup →](<02_Back_up_the_database_and_log_using.md>) · section 1/5 of [File-snapshot backups for database files in Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - SQL Server file-snapshot backup uses Azure snapshots to speed up backups and restores of database files stored in Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### What is a SQL Server file-snapshot backup?

A file-snapshot backup is a set of Azure snapshots of the blobs that contain the database files, plus a backup file with pointers to those file-snapshots. Each file-snapshot resides in the container with the base blob.

You can write the backup file to URL, disk, or tape, but you should back up to URL whenever possible. For more information, see [BACKUP](<../backup_transact_sql/_index.md>) and [SQL Server backup to URL for Azure Blob Storage](<../sql_server_backup_to_url/_index.md>).

![Diagram of the architecture of snapshot feature.](<../../../_media/snapshot_backup_flat_67b907.png>)

Deleting the base blob invalidates the backup set. You can't drop a blob that contains file-snapshots unless you explicitly choose to delete the blob along with all its file-snapshots. Dropping a database or a data file doesn't delete the base blob or any of its file-snapshots, and deleting the backup file doesn't delete any of the file-snapshots in the backup set. To delete a file-snapshot backup set, use the `sys.sp_delete_backup` system stored procedure.

**Full database backup**: A full file-snapshot backup takes an Azure snapshot of each data and log file in the database, establishes the transaction log backup chain, and writes the file-snapshot locations to the backup file.

**Transaction log backup**: A transaction log file-snapshot backup takes a file-snapshot of every database file (not just the transaction log), records the file-snapshot locations in the backup file, and truncates the transaction log.

> **Important**
> After the initial full backup that establishes the transaction log backup chain (which can itself be a file-snapshot backup), you need only transaction log backups. Each transaction log file-snapshot backup set contains file-snapshots of every database file, so you can use it for either a database restore or a log restore. You don't need extra full or differential backups because Azure Blob Storage handles the differences between each file-snapshot and the current state of the base blob.

For a tutorial on using SQL Server with Azure Blob Storage, see [Tutorial: Use Azure Blob Storage with SQL Server](<../../Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/_index.md>).

### Restore using file-snapshot backups

Each file-snapshot backup set contains a file-snapshot of every database file, so a restore needs at most two adjacent file-snapshot backup sets. This requirement is true whether the backup set comes from a full database backup or a log backup. With traditional streaming backup, the restore process needs the full backup, a differential backup, and one or more transaction log backups. The recovery step is the same for both approaches.

**To the time of any backup set**: To restore a database to the time of a specific file-snapshot backup set, `RESTORE DATABASE` needs only that backup set and the base blobs. Because `RESTORE DATABASE` works with a transaction log file-snapshot backup set, you typically use a transaction log backup set and rarely use a full database backup set. See the example later in this article.

**To a point in time between two file-snapshot backup sets**: To restore a database to a specific point in time between two adjacent transaction log backup sets, `RESTORE DATABASE` needs only two transaction log backup sets: one from before the point in time to which you want to restore the database, and one from after. Run `RESTORE DATABASE ... WITH NORECOVERY` using the earlier backup set, and then run `RESTORE LOG ... WITH RECOVERY` using the later one. Use the `STOPAT` argument to specify the point in time at which to stop the recovery from the transaction log backup. See the example later in this article.

### File-backup set maintenance

**Deleting a file-snapshot backup set**: You can't overwrite a file-snapshot backup set with the `FORMAT` argument. The `FORMAT` argument isn't permitted because it can orphan file-snapshots from the original file-snapshot backup. To delete a backup set, use the `sys.sp_delete_backup` system stored procedure. It removes the backup file and every file-snapshot in the set. Other deletion methods might remove the backup file but leave the file-snapshots behind.

**Deleting orphaned backup file-snapshots**: You might end up with orphaned file-snapshots if you delete the backup file without `sys.sp_delete_backup`, or if you drop a database or data file while its blobs still have associated backup file-snapshots. To find candidates, use the `sys.fn_db_backup_file_snapshots` system function to list every file-snapshot for the database files. To see which file-snapshots belong to a specific backup set, use the `RESTORE FILELISTONLY` system stored procedure. Then remove an orphan with the `sys.sp_delete_backup_file_snapshot` system stored procedure. See the examples later in this article.

For more information, see:

- [sp_delete_backup](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/snapshot-backup-sp-delete-backup)
- [sys.fn_db_backup_file_snapshots](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_db_backup_file_snapshots_transact_sql.md>)
- [sp_delete_backup_file_snapshot](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/snapshot_backup_sp_delete_backup_file_snapsho.md>)
- [RESTORE Statements - FILELISTONLY](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-filelistonly-transact-sql)

### Considerations and limitations

**Premium storage**: When you use premium storage, the following limitations apply:

- You can't store the backup file itself by using premium storage.
- You can't set the frequency of backups to be shorter than 10 minutes.
- You can store up to 100 snapshots.
- You must use `RESTORE WITH MOVE`.

- For more information about premium storage, see [Premium Storage: High-Performance Storage for Azure Virtual Machine Workloads](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types).

**Single storage account**: The file-snapshot and destination blobs must use the same storage account.

**Bulk recovery model**: If you use the bulk-logged recovery model with a transaction log backup that contains minimally logged transactions, you can't restore the log (including point in time recovery) from that backup. Instead, restore the database to the time of the file-snapshot backup set. The same limitation applies to streaming backup.

**Online restore**: You can't perform an online restore from a file-snapshot backup. For more information about online restore, see [Online Restore (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/online-restore-sql-server).

**Billing**: SQL Server file-snapshot backup adds charges as data changes. For more information, see [Understanding How Snapshots Accrue Charges](https://learn.microsoft.com/en-us/rest/api/storageservices/Understanding-How-Snapshots-Accrue-Charges).

**Archival**: You can archive a file-snapshot backup to Azure Blob Storage or to streaming backup. For Azure Blob Storage, copy the snapshots in the file-snapshot backup set into separate blobs. For streaming backup, restore the file-snapshot backup as a new database, and then take a regular streaming backup with compression and/or encryption. You can keep the archive as long as desired, independent of the base blobs.

> **Important**
> Maintaining multiple file-snapshot backups has only a small performance overhead, but maintaining too many can affect I/O performance on the database. Keep only the file-snapshot backups you need to meet your recovery point objective.
