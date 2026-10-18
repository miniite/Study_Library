---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/back_up_and_restore_of_sql_server_databases/08_Create_backups"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Back up and restore SQL Server databases - Create backups

[← Work with backup devices and backup media](<07_Work_with_backup_devices_and_backu.md>) · [Restore data backups →](<09_Restore_data_backups.md>) · section 8/11 of [Back up and restore SQL Server databases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - This article describes the benefits of backing up SQL Server databases and introduces backup and restore strategies and security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For partial or copy-only backups, use the Transact-SQL [BACKUP](<../backup_transact_sql/_index.md>) statement with the `PARTIAL` or `COPY_ONLY` option, respectively.

<a id="using-ssms"></a>

### Use SSMS

- [Create a full database backup](<../create_a_full_database_backup_sql_server/_index.md>)
- [Back up a transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-a-transaction-log-sql-server)
- [Back up files and filegroups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-files-and-filegroups-sql-server)
- [Create a differential database backup (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-differential-database-backup-sql-server)

<a id="using-t-sql"></a>

### Use T-SQL

- [Use Resource Governor to limit CPU usage by backup compression](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/use-resource-governor-to-limit-cpu-usage-by-backup-compression-transact-sql)
- [Back up the transaction log when the database is damaged (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-the-transaction-log-when-the-database-is-damaged-sql-server)
- [Enable or disable backup checksums during backup or restore (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/enable-or-disable-backup-checksums-during-backup-or-restore-sql-server)
- [Specify backup or restore to continue or stop after error](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/specify-if-backup-or-restore-continues-or-stops-after-error)
