---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/19_Related_content"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Related content

[← Examples](<18_Examples.md>) · [Syntax →](<20_Syntax.md>) · section 19/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Backup Devices (SQL Server)](<../backup_devices_sql_server/_index.md>)
- [Media sets, media families, and backup sets (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/media-sets-media-families-and-backup-sets-sql-server)
- [Tail-log backups (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/tail-log-backups-sql-server)
- [ALTER DATABASE (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql)
- [DBCC SQLPERF (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-sqlperf-transact-sql)
- [RESTORE Statements (Transact-SQL)](<../restore_statements_transact_sql/_index.md>)
- [RESTORE Statements - FILELISTONLY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-filelistonly-transact-sql)
- [RESTORE statements - HEADERONLY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-headeronly-transact-sql)
- [RESTORE Statements - LABELONLY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-labelonly-transact-sql)
- [RESTORE Statements - VERIFYONLY (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-verifyonly-transact-sql)
- [sys.sp_addumpdevice (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addumpdevice-transact-sql)
- [sys.sp_configure (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-configure-transact-sql)
- [sys.sp_helpfile (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-helpfile-transact-sql)
- [sys.sp_helpfilegroup (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-helpfilegroup-transact-sql)
- [Server configuration options](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/server-configuration-options-sql-server)
- [Piecemeal Restore of Databases With Memory-Optimized Tables](<../../../01_Architecture_and_Storage/In-Memory_OLTP/piecemeal_restore_of_databases_with_memory_op.md>)

    :::column:::
        [SQL Server](<_index.md>)
    :::column-end:::
    :::column:::
        ***\* SQL Managed Instance \**** &nbsp;
    :::column-end:::

&nbsp;

## Azure SQL Managed Instance

Backs up a SQL database in Azure SQL Managed Instance. [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-managed-instance?view=azuresql-mi&preserve-view=true) has automatic backups. You can create full database `COPY_ONLY` backups. Differential, log, and file snapshot backups aren't supported.

Also applies to [SQL Managed Instance enabled by Azure Arc](https://learn.microsoft.com/en-us/azure/azure-arc/data/managed-instance-overview).
