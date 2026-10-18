---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_statements_transact_sql/07_Interoperability"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# RESTORE Statements (Transact-SQL) - Interoperability

[← Remarks](<06_Remarks.md>) · [REPLACE option impact →](<08_REPLACE_option_impact.md>) · section 7/16 of [RESTORE Statements (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/16)** - RESTORE Statements restore SQL database backups taken using the BACKUP command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Database settings and restoring

During a restore, most of the database options that are settable using ALTER DATABASE are reset to the values in force at the time of the end of backup.

Using the WITH RESTRICTED_USER option, however, overrides this behavior for the user access option setting. This setting is always set following a RESTORE statement, which includes the WITH RESTRICTED_USER option.

### <a id="restoring-an-encrypted-database"></a> Restore an encrypted database

To restore a database that is encrypted, you must have access to the certificate or asymmetric key that was used to encrypt the database. Without the certificate or asymmetric key, the database cannot be restored. As a result, the certificate that is used to encrypt the database encryption key must be retained as long as the backup is needed. For more information, see [SQL Server Certificates and Asymmetric Keys](https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-server-certificates-and-asymmetric-keys).

### <a id="restoring-a-database-enabled-for-vardecimal-storage"></a> Restore a database enabled for vardecimal storage

Backup and restore work correctly with the **vardecimal** storage format. For more information about **vardecimal** storage format, see [sp_db_vardecimal_storage_format](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-db-vardecimal-storage-format-transact-sql).

### Restore full-text data

Full-text data is restored together with other database data during a complete restore. Using the regular `RESTORE DATABASE database_name FROM backup_device` syntax, the full-text files are restored as part of the database file restore.

The RESTORE statement also can be used to perform restores to alternate locations, differential restores, file and filegroup restores, and differential file and filegroup restores of full-text data. In addition, RESTORE can restore full-text files only, as well as with database data.

> **Note**
> Full-text catalogs imported from SQL Server 2005 (9.x) are still treated as database files. For these, the SQL Server 2005 (9.x) procedure for backing up full-text catalogs remains applicable, except that pausing and resuming during the backup operation are no longer necessary. For more information, see [Backing Up and Restoring Full-Text Catalogs](https://learn.microsoft.com/en-us/sql/relational-databases/search/back-up-and-restore-full-text-catalogs-and-indexes).

### Restore to SQL Server 2022 and the auto drop feature

When restoring a database to SQL Server 2022 (16.x) from a previous version, it is recommended to execute `sp_updatestats` on the database, setting the proper metadata for the statistics auto drop feature. For more information, see [statistics auto drop option](<../../../03_Statistics_and_Cardinality/Statistics_Objects/statistics/_index.md>).

### SQL Server Big Data Clusters

Certain operations, including configuring server (instance level) settings, or manually adding a database to an availability group, require a connection to the SQL Server instance. Operations like `sp_configure`, `RESTORE DATABASE`, or any DDL command in a database belonging to an availability group require a connection to the SQL Server instance. By default, a big data cluster doesn't include an endpoint that enables a connection to the instance. You must expose this endpoint manually.

For instructions, see [Connect to databases on the primary replica](https://learn.microsoft.com/en-us/sql/big-data-cluster/deployment-high-availability#instance-connect).

## Metadata

SQL Server includes backup and restore history tables that track the backup and restore activity for each server instance. When a restore is performed, the backup history tables are also modified. For information on these tables, see [Backup History and Header Information](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-history-and-header-information-sql-server).
