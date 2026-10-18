---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/12_Arguments_Log_specific_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Arguments - Log-specific options

[← Arguments - Tape options](<11_Arguments_Tape_options.md>) · [About working with SQL Server backups →](<13_About_working_with_SQL_Server_back.md>) · section 12/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These options are only used with `BACKUP LOG`.

> **Note**
> If you don't want to take log backups, use the simple recovery model. For more information, see [Recovery models (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server).

#### { NORECOVERY | STANDBY = *undo_file_name* }

- NORECOVERY

  Backs up the tail of the log and leaves the database in the RESTORING state. `NORECOVERY` is useful when failing over to a secondary database or when saving the tail of the log before a `RESTORE` operation.

  To perform a best-effort log backup that skips log truncation and then take the database into the RESTORING state atomically, use the `NO_TRUNCATE` and `NORECOVERY` options together.

- STANDBY = *standby_file_name*

  Backs up the tail of the log and leaves the database in a read-only and `STANDBY` state. The `STANDBY` clause writes standby data (performing rollback, but with the option of further restores). Using the `STANDBY` option is equivalent to `BACKUP LOG WITH NORECOVERY` followed by a `RESTORE WITH STANDBY`.

  Using standby mode requires a standby file, specified by *standby_file_name*, whose location is stored in the log of the database. If the specified file already exists, the Database Engine overwrites it; if the file doesn't exist, the Database Engine creates it. The standby file becomes part of the database.

  This file holds the rolled back changes, which must be reversed if `RESTORE LOG` operations are to be subsequently applied. There must be enough disk space for the standby file to grow so that it can contain all the distinct pages from the database that were modified by rolling back uncommitted transactions.

#### NO_TRUNCATE

Specifies that the transaction log shouldn't be not truncated and causes the Database Engine to attempt the backup regardless of the state of the database. Thus, a backup taken with `NO_TRUNCATE` might have incomplete metadata. This option allows backing up the transaction log in situations where the database is damaged.

The `NO_TRUNCATE` option of `BACKUP LOG` is equivalent to specifying both `COPY_ONLY` and `CONTINUE_AFTER_ERROR`.

Without the `NO_TRUNCATE` option, the database must be in the `ONLINE` state. If the database is in the SUSPENDED state, you might be able to create a backup by specifying `NO_TRUNCATE`. But if the database is in the `OFFLINE` or `EMERGENCY` state, `BACKUP` isn't allowed even with `NO_TRUNCATE`. For information about database states, see [Database states](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-states).
