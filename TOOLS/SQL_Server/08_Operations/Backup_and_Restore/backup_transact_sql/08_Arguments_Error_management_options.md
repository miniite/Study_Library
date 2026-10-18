---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/08_Arguments_Error_management_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Arguments - Error management options

[← Arguments - Data transfer options](<07_Arguments_Data_transfer_options.md>) · [Arguments - Compatibility options →](<09_Arguments_Compatibility_options.md>) · section 8/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These options allow you to determine whether backup checksums are enabled for the backup operation and whether the operation stops on encountering an error.

#### { NO_CHECKSUM | CHECKSUM }

Controls whether backup checksums are enabled.

- NO_CHECKSUM

  Explicitly disables the generation of backup checksums (and the validation of page checksums). This is the default behavior.

- CHECKSUM

  Specifies that the backup operation verifies each page for checksum and torn page, if enabled and available, and generate a checksum for the entire backup.

Using backup checksums might affect workload and backup throughput.

For more information, see [Possible Media Errors During Backup and Restore (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/possible-media-errors-during-backup-and-restore-sql-server).

#### { STOP_ON_ERROR | CONTINUE_AFTER_ERROR }

Controls whether a backup operation stops or continues after encountering a page checksum error.

- STOP_ON_ERROR

  Instructs `BACKUP` to fail if a page checksum doesn't verify. This is the default behavior.

- CONTINUE_AFTER_ERROR

  Instructs `BACKUP` to continue despite encountering errors such as invalid checksums or torn pages.

If you're unable to back up the tail of the log using the `NO_TRUNCATE` option when the database is damaged, you can attempt a [tail-log log backup](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/tail-log-backups-sql-server) by specifying `CONTINUE_AFTER_ERROR` instead of `NO_TRUNCATE`.

For more information, see [Possible Media Errors During Backup and Restore (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/possible-media-errors-during-backup-and-restore-sql-server).
