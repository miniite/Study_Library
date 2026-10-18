---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/back_up_and_restore_of_sql_server_databases/07_Work_with_backup_devices_and_backu"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Back up and restore SQL Server databases - Work with backup devices and backup media

[← Monitor progress with XEvent](<06_Monitor_progress_with_XEvent.md>) · [Create backups →](<08_Create_backups.md>) · section 7/11 of [Back up and restore SQL Server databases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - This article describes the benefits of backing up SQL Server databases and introduces backup and restore strategies and security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Define a logical backup device for a disk file (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/define-a-logical-backup-device-for-a-disk-file-sql-server)
- [Define a logical backup device for a tape drive (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/define-a-logical-backup-device-for-a-tape-drive-sql-server)
- [Specify a disk or tape backup destination (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/specify-a-disk-or-tape-as-a-backup-destination-sql-server)
- [Delete a backup device (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/delete-a-backup-device-sql-server)
- [Set the expiration date on a backup (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/set-the-expiration-date-on-a-backup-sql-server)
- [View the contents of a backup tape or file (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/view-the-contents-of-a-backup-tape-or-file-sql-server)
- [View the data and log files in a backup set (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/view-the-data-and-log-files-in-a-backup-set-sql-server)
- [View the properties and contents of a logical backup device (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/view-the-properties-and-contents-of-a-logical-backup-device-sql-server)
- [Restore a backup from a device (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-backup-from-a-device-sql-server)

<a id="creating-backups"></a>
