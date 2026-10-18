---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_statements_transact_sql/03_About_Restore_Scenarios"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RESTORE Statements (Transact-SQL) - About Restore Scenarios

[← Syntax](<02_Syntax.md>) · [Additional Considerations About RESTORE Options →](<04_Additional_Considerations_About_RE.md>) · section 3/16 of [RESTORE Statements (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/16)** - RESTORE Statements restore SQL database backups taken using the BACKUP command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server supports a variety of restore scenarios:

- Complete database restore

  Restores the entire database, beginning with a full database backup, which may be followed by restoring a differential database backup (and log backups). For more information, see [Complete Database Restores - Simple Recovery Model](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/complete-database-restores-simple-recovery-model) or [Complete Database Restores - Full Recovery Model](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/complete-database-restores-full-recovery-model).

- File restore

  Restores a file or filegroup in a multi-filegroup database. Under the simple recovery model, the file must belong to a read-only filegroup. After a full file restore, a differential file backup can be restored. For more information, see [File Restores - Full Recovery Model](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-restores-full-recovery-model) and [File Restores - Simple Recovery Model](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-restores-simple-recovery-model).

- Page restore

  Restores individual pages. Page restore is available only under the full and bulk-logged recovery models. For more information, see [Restore Pages - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-pages-sql-server).

- Piecemeal restore

  Restores the database in stages, beginning with the primary filegroup and one or more secondary filegroups. A piecemeal restore begins with a RESTORE DATABASE using the PARTIAL option and specifying one or more secondary filegroups to be restored. For more information, see [Piecemeal Restores - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/piecemeal-restores-sql-server).

- Recovery only

  Recovers data that is already consistent with the database and needs only to be made available. For more information, see [Recover a Database Without Restoring Data](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recover-a-database-without-restoring-data-transact-sql).

- Transaction log restore.

  Under the full or bulk-logged recovery model, restoring log backups is required to reach the desired recovery point. For more information about restoring log backups, see [Apply Transaction Log Backups - SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/apply-transaction-log-backups-sql-server).

- Prepare an availability database for an Always On availability group

  For more information, see [Manually Prepare a Secondary Database for an Availability Group - SQL Server](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/manually-prepare-a-secondary-database-for-an-availability-group-sql-server).

- Prepare a mirror database for database mirroring

  For more information, see [Prepare a Mirror Database for Mirroring - SQL Server](https://learn.microsoft.com/en-us/sql/database-engine/database-mirroring/prepare-a-mirror-database-for-mirroring-sql-server).

- Online Restore

  > **Note**
  > Online restore is allowed only in Enterprise edition of SQL Server.

Where online restore is supported, if the database is online, file restores and page restores are automatically online restores and, also, restores of secondary filegroup after the initial stage of a piecemeal restore.

  > **Note**
  > Online restores can involve [deferred transactions](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/deferred-transactions-sql-server).

For more information, see [Online Restore](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/online-restore-sql-server).
