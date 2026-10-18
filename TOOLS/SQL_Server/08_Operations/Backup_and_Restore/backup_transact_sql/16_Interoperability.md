---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/16_Interoperability"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Interoperability

[← Remarks](<15_Remarks.md>) · [Security →](<17_Security.md>) · section 16/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 16/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server uses an online backup process to allow a database backup while the database is still in use. During a backup, most operations are possible; for example, `INSERT`, `UPDATE`, or `DELETE` statements are allowed during a backup operation.

Operations that can't run during a database or transaction log backup include:

- File management operations such as the `ALTER DATABASE` statement with either the `ADD FILE` or `REMOVE FILE` options.

- Shrink database or shrink file operations. This includes autoshrink operations.

If a backup operation overlaps with a file management or `DBCC SHRINK` operation, a conflict arises. Regardless of which of the conflicting operation began first, the second operation waits for the lock set by the first operation to time out (the timeout period is controlled by a session timeout setting). If the lock is released during the timeout period, the second operation continues. If the lock times out, the second operation fails.

## Metadata

SQL Server includes the following backup history tables that track backup activity:

- [backupfile](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/backupfile-transact-sql)
- [backupfilegroup](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/backupfilegroup-transact-sql)
- [backupmediafamily](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/backupmediafamily-transact-sql)
- [backupmediaset](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/backupmediaset-transact-sql)
- [backupset](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/backupset-transact-sql)

When a restore is performed, if the backup set wasn't already recorded in the `msdb` database, the backup history tables might be modified.
