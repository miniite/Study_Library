---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/back_up_and_restore_of_sql_server_databases/04_Best_practice_recommendations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Back up and restore SQL Server databases - Best practice recommendations

[← Backup and restore strategies](<03_Backup_and_restore_strategies.md>) · [Security risk of restoring backups from untrusted sources →](<05_Security_risk_of_restoring_backups.md>) · section 4/11 of [Back up and restore SQL Server databases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - This article describes the benefits of backing up SQL Server databases and introduces backup and restore strategies and security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Don't grant the accounts that perform backup or restore operations more privileges than necessary. For more information, see [backup](<../backup_transact_sql/17_Security.md#permissions>) and [restore](<../restore_statements_transact_sql/10_Security.md#permissions>) for specific permission details. [Encrypt](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) database backups and, if possible, [compress](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-compression-sql-server) them.

Use consistent file extensions to make backups easier to identify and manage. SQL Server doesn't require or enforce these extensions, but consistency helps with operational tasks such as configuring antivirus exclusions for backup files. For more information, see [Configure antivirus software to work with SQL Server](https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/security/antivirus-and-sql-server).

- Database backup files should have the `.BAK` extension.
- Log backup files should have the `.TRN` extension.

### Use separate storage

Place your database backups in a separate physical location or on a separate device from the database files. When the physical drive that stores your databases fails or crashes, recovery depends on your ability to access the separate drive or remote device that stored the backups. You can create several logical volumes or partitions from the same physical disk drive. Carefully review the disk partition and logical volume layouts before you choose a storage location for the backups.

### Choose appropriate recovery model

Backup and restore operations occur within the context of a [recovery model](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server). A recovery model is a database property that controls how the transaction log is managed. Therefore, a database's recovery model determines what types of backup and restore scenarios the database supports, and the size of its transaction log backups. Typically, a database uses either the simple recovery model or the full recovery model. You can augment the full recovery model by switching to the bulk-logged recovery model before bulk operations. For an introduction to these recovery models and how they affect transaction log management, see [the transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/logs/the-transaction-log-sql-server).

The best choice of database recovery model depends on your business requirements. To avoid transaction log management and simplify backup and restore, use the simple recovery model. To minimize work-loss exposure at the cost of administrative overhead, use the full recovery model. To minimize the effect on log size during bulk-logged operations while still allowing recovery of those operations, use the bulk-logged recovery model. For information about the effect of recovery models on backup and restore, see [Backup overview (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-overview-sql-server).

### Design your backup strategy

After you select a recovery model that meets your business requirements for a specific database, plan and implement a matching backup strategy. The best backup strategy depends on several factors. The following factors are especially important:

- How many hours a day do applications need to access the database?

  If there's a predictable off-peak period, you should schedule full database backups for that period.

- How frequently are changes and updates likely to occur?

  If changes are frequent, consider:

  - Under the simple recovery model, you can schedule differential backups between full database backups. A differential backup captures only the changes since the last full database backup.

  - Under the full recovery model, you can schedule frequent log backups. Scheduling differential backups between full backups can reduce restore time by reducing the number of log backups you have to restore after restoring the data.

- Are changes likely to occur in only a small part of the database, or in a large part?

  For a large database in which changes are concentrated in a subset of the files or filegroups, partial backups or full file backups can be useful. For more information, see [Partial Backups (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/partial-backups-sql-server) and [Full File Backups (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/full-file-backups-sql-server).

- How much disk space does a full database backup require?
- How far in the past does your business require to maintain backups?

  Ensure you have a proper backup schedule that matches the application's needs and business requirements. As backups age, the risk of data loss grows unless you have a way to regenerate all the data up to the point of failure. Before you dispose of old backups because of storage limits, consider whether you need recovery that far in the past.

### Estimate the size of a full database backup

Before you implement a backup and restore strategy, estimate how much disk space a full database backup uses. The backup operation copies the data in the database to the backup file. The backup contains only the actual data in the database, not any unused space. Therefore, the backup is usually smaller than the database itself. To estimate the size of a full database backup, use the `sp_spaceused` system stored procedure. For more information, see [sp_spaceused](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-spaceused-transact-sql).

### Schedule backups

A backup operation has minimal effect on running transactions, so you can run backups during regular operations. You can perform a SQL Server backup with minimal effect on production workloads.

> **Note**
> For information about concurrency restrictions during backup, see [Backup overview (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-overview-sql-server).

After you decide what types of backups you need and how often to perform each type, schedule regular backups as part of a database maintenance plan. For information about maintenance plans and how to create them for database backups and log backups, see [Use the Maintenance Plan Wizard](https://learn.microsoft.com/en-us/sql/relational-databases/maintenance-plans/use-the-maintenance-plan-wizard).

### Test your backups

You don't have a restore strategy until you test your backups. Thoroughly test your backup strategy for each database by restoring a copy of the database onto a test system. You must test restoring every type of backup that you intend to use. After you restore the backup, run `DBCC CHECKDB` against the database to confirm the backup media isn't damaged.

### Verify media stability and consistency

Use the verification options provided by the backup utilities (`BACKUP` T-SQL command, SQL Server Maintenance Plans, your backup software or solution, and so on). For an example, see [RESTORE Statements - VERIFYONLY](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-verifyonly-transact-sql).

Use advanced features such as `BACKUP CHECKSUM` to detect problems with the backup media itself. For more information, see [Possible Media Errors During Backup and Restore (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/possible-media-errors-during-backup-and-restore-sql-server).

### Document backup/restore strategy

Document your backup and restore procedures, and keep a copy of the documentation in your run book.

You should also maintain an operations manual for each database. This operations manual should document the location of the backups, backup device names (if any), and the time required to restore the test backups.
