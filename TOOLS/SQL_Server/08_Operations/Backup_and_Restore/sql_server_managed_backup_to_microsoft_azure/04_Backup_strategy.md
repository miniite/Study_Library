---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_managed_backup_to_microsoft_azure/04_Backup_strategy"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server managed backup to Microsoft Azure - Backup strategy

[← Components](<03_Components.md>) · [Supportability →](<05_Supportability.md>) · section 4/6 of [SQL Server managed backup to Microsoft Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - SQL Server Managed Backup to Microsoft Azure manages and automates SQL Server backups to Microsoft Azure Blob storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections describe a backup strategy for SQL Server managed backup to Microsoft Azure.

### Backup scheduling

You can specify a custom backup schedule using the system stored procedure [managed_backup.sp_backup_config_schedule](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-schedule-transact-sql). If you don't specify a custom schedule, the type of backups scheduled and the backup frequency is determined based on the workload of the database. The retention period settings are used to determine the length of time a backup file should be retained in the storage and the ability to recover the database to a point-in-time within the retention period.

### Backup file naming conventions

SQL Server managed backup to Microsoft Azure uses the container that you specify, so you have control over the name of the container. For the backup files, non availability databases are named using the following convention: The name is created using the first 40 characters of the database name, the database GUID without the `-`, and the timestamp. The underscore character is inserted between segments as separators. The `.bak` file extension is used for full backup and `.log` for log backups. For databases in an availability group (AG), in addition to the file naming convention described previously, the AG database GUID is added after the 40 characters of the database name. The AG database GUID value is the value for group_database_id in `sys.databases`.

### Full database backup

SQL Server managed backup to Microsoft Azure agent schedules a full database backup if any of the following conditions is true.

- A database is SQL Server managed backup to Microsoft Azure enabled for the first time, or when SQL Server managed backup to Microsoft Azure is enabled with default settings at the instance level.

- The log growth since last full database backup is equal to or larger than 1 GB.

- The maximum time interval of one week has passed since the last full database backup.

- The log chain is broken. SQL Server managed backup to Microsoft Azure periodically checks to see whether the log chain is intact by comparing the first and last LSNs of the backup files. If there's break in the log chain for any reason, SQL Server managed backup to Microsoft Azure schedules a full database backup. The most common reason for log chain breaks is probably a backup command issued using Transact-SQL or through the Backup task in SQL Server Management Studio. Other common scenarios include accidental deletion of the backup log files, or accidental overwrites of backups.

### Transaction log backup

SQL Server managed backup to Microsoft Azure schedules a log backup if any of the following conditions is true:

- No log backup history can be found. This is usually true when SQL Server managed backup to Microsoft Azure is enabled for the first time.

- The transaction log space used is 5 MB or larger.

- The maximum time interval of 2 hours since the last log backup is reached.

- Anytime the transaction log backup is lagging behind a full database backup. The goal is to keep the log chain ahead of full backup.

## Retention period settings

When enabling backup, you must set the retention period in days: The minimum is 1 day, and maximum is 90 days.

SQL Server managed backup to Microsoft Azure based on the retention period settings, assesses the ability to recover to a point in time in the specified time, to determine what backup files to keep and identifying the backup files to delete. The backup_finish_date of the backup is used to determine and match the time specified by the retention period settings.

## Considerations

For a database, if there's an existing full database backup job running, then SQL Server managed backup to Microsoft Azure waits for the current job to be completed before doing another full database backup for the same database. Similarly, only one transaction log backup can be running at a given time. However, a full database backup and a transaction log backup can run concurrently. Failures are logged as Extended Events.

If more than 10 concurrent full database backups are scheduled, a warning is issued through the debug channel of Extended Events. SQL Server managed backup to Microsoft Azure then maintains a priority queue for the remaining databases that require a backup until the all backups are scheduled and completed.

<a id="support_limits"></a>
