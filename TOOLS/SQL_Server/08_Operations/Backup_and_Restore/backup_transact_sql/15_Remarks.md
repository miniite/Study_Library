---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/15_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Remarks

[← Additional considerations about BACKUP options](<14_Additional_considerations_about_BA.md>) · [Interoperability →](<16_Interoperability.md>) · section 15/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Database or log backups can be appended to any disk or tape device, allowing a database and its transaction logs to be kept within one physical location.

The `BACKUP` statement isn't allowed in an explicit or implicit transaction.

You can't back up a database in the following states:

- Restoring
- Standby
- Read only

Cross-platform backup operations, even between different processor types, can be performed as long as the collation of the database is supported by the operating system.

Starting with SQL Server 2016 (13.x), setting `MAXTRANSFERSIZE` **larger than 65536 (64 KB)** enables an optimized compression algorithm for [Transparent data encryption (TDE)](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) encrypted databases that first decrypts a page, compresses it, and then encrypts it again. If `MAXTRANSFERSIZE` isn't specified, or if `MAXTRANSFERSIZE = 65536` (64 KB) is used, backup compression with TDE encrypted databases directly compresses the encrypted pages, and might not yield good compression ratios. For more information, see [Backup Compression for TDE-enabled Databases](https://learn.microsoft.com/en-us/archive/blogs/sqlcat/sqlsweet16-episode-1-backup-compression-for-tde-enabled-databases).

Starting with SQL Server 2019 (15.x) CU5, setting `MAXTRANSFERSIZE` is no longer required to enable this optimized compression algorithm with TDE. If the backup command is specified `WITH COMPRESSION` or the *backup compression default* server configuration is set to 1, `MAXTRANSFERSIZE` is automatically increased to 128 K to enable the optimized algorithm. If `MAXTRANSFERSIZE` is specified on the backup command with a value > 64 K, the provided value is honored. In other words, SQL Server never automatically decreases the value, only increases it. If you need to back up a TDE encrypted database with `MAXTRANSFERSIZE = 65536`, you must specify `WITH NO_COMPRESSION` or ensure that the *backup compression default* server configuration is set to 0.

> **Note**
> There are some cases where the default `MAXTRANSFERSIZE` is greater than 64K:
>
> - When the database has multiple data files created, it uses `MAXTRANSFERSIZE` > 64K.
> - When performing backup to URL to Azure Blob Storage, the default `MAXTRANSFERSIZE = 1048576` (1 MB).
> - When performing backup to URL to S3-compatible object storage, the default `MAXTRANSFERSIZE = 10485760` (10 MB).
>
> Even if one of these conditions applies, you must explicitly set `MAXTRANSFERSIZE` greater than 64K in your backup command in order to get the optimized backup compression algorithm, unless you're on SQL Server 2019 (15.x) CU5 or later.

By default, every successful backup operation adds an entry in the SQL Server error log and in the system event log. If you back up the log very frequently, these success messages accumulate quickly, resulting in large error logs that can make finding other messages difficult. In such cases you can suppress these log entries by using trace flag 3226, if none of your automation or monitoring depends on those entries. For more information, see [Set trace flags with DBCC TRACEON](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql).
