---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/create_a_full_database_backup_sql_server/01_Recommendations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a full database backup - Recommendations

[← overview](<_index.md>) · [Use SQL Server Management Studio →](<02_Use_SQL_Server_Management_Studio.md>) · section 1/6 of [Create a full database backup](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to create a full database backup in SQL Server by using SQL Server Management Studio, Transact-SQL, or PowerShell.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- As a database grows, full database backups take longer and require more storage. For large databases, supplement full backups with a series of [differential database backups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/differential-backups-sql-server).

- Estimate the size of a full database backup with the [sp_spaceused](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-spaceused-transact-sql) system stored procedure.

- By default, each successful backup adds an entry to the SQL Server error log and the system event log. Frequent backups can fill these logs and make other messages hard to find.

  To suppress backup log entries, use [trace flag 3226](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql#tf3226), provided your scripts don't rely on them.

<a id="Restrictions"></a>

## Limitations

You can't use the `BACKUP` statement in an explicit or implicit transaction.

You can't restore backups from newer versions of SQL Server on earlier versions. For example, you can't restore a SQL Server 2025 (17.x) backup on SQL Server 2022 (16.x).

<a id="Security"></a>

## Security

`TRUSTWORTHY` is set to `OFF` on a database backup. To set `TRUSTWORTHY` to `ON`, see [ALTER DATABASE SET options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-set-options).

Starting with SQL Server 2012 (11.x), the `PASSWORD` and `MEDIAPASSWORD` options aren't available for creating backups. You can still restore backups created with passwords.

<a id="Permissions"></a>

## Permissions

`BACKUP DATABASE` and `BACKUP LOG` permissions default to members of the **sysadmin** fixed server role, and the **db_owner** and **db_backupoperator** fixed database roles.

The SQL Server service account must have read and write permissions on the backup device's physical file. Ownership or permission problems on that file prevent backup and restore operations, and only appear when the backup or restore operation runs.

For example, the [sp_addumpdevice](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addumpdevice-transact-sql) system stored procedure, which adds a backup device entry to the system tables, **doesn't** validate file access.

<a id="SSMSProcedure"></a>
