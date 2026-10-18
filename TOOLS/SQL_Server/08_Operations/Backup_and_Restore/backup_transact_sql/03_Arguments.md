---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/03_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Arguments

[← Syntax](<02_Syntax.md>) · [Arguments - WITH options →](<04_Arguments_WITH_options.md>) · section 3/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### DATABASE

Specifies a complete database backup. If a list of files and filegroups is specified, only those files and filegroups are backed up. During a full or differential database backup, SQL Server backs up enough of the transaction log to produce a consistent database when the backup is restored.

When you restore a backup created by `BACKUP DATABASE` (a *data backup*), the entire backup is restored. Only a log backup can be restored to a specific time or transaction within the backup.

> **Note**
> Only a full database backup can be performed on the `master` database.

#### LOG

Specifies a backup of the transaction log only. The log is backed up from the last successfully executed log backup to the current end of the log. Before you can create the first log backup, you must create a full backup.

You can restore a log backup to a specific time or transaction within the backup by specifying `WITH STOPAT`, `STOPATMARK`, or `STOPBEFOREMARK` in your [RESTORE LOG](<../restore_statements_transact_sql/_index.md>) statement.

> **Note**
> After a typical log backup, some transaction log records become inactive, unless you specify `WITH NO_TRUNCATE` or `COPY_ONLY`. The log is truncated after all the records within one or more virtual log files become inactive. If the log isn't being truncated after routine log backups, something might be delaying log truncation. For more information, see [Factors that can delay log truncation](https://learn.microsoft.com/en-us/sql/relational-databases/logs/the-transaction-log-sql-server#FactorsThatDelayTruncation).

#### GROUP (\<database>, ...n)

**Applies to:** SQL Server 2022 (16.x) and later versions.

Back up a group of databases. Uses snapshot backup. Requires `WITH METADATA_ONLY`. See [Create a Transact-SQL snapshot backup](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-transact-sql-snapshot-backup).

#### SERVER

**Applies to:** SQL Server 2022 (16.x) and later versions.

Back up all databases on an instance of SQL Server. Uses snapshot backup. Requires `WITH METADATA_ONLY`. See [Create a Transact-SQL snapshot backup](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-transact-sql-snapshot-backup).

#### METADATA_ONLY

**Applies to:** SQL Server 2022 (16.x) and later versions.

Required for snapshot backup. `BACKUP SERVER`, or `BACKUP GROUP...` See [Create a Transact-SQL snapshot backup](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-transact-sql-snapshot-backup).

`METADATA_ONLY` is synonymous with `SNAPSHOT`. Virtual device interface (VDI) uses `SNAPSHOT`. For information about VDI, see [Virtual device interface (VDI) reference](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/vdi-reference/reference-virtual-device-interface).

#### { *database_name* | *@database_name_var* }

The database from which the transaction log, partial database, or complete database is backed up. If supplied as a variable (*@database_name_var*), this name can be specified either as a string constant (*@database_name_var* = *database name*) or as a variable of character string data type, except for the **ntext** or **text** data types.

> **Note**
> The mirror database in a database mirroring partnership can't be backed up.

#### \<file_or_filegroup> [ , ...*n* ]

Used only with `BACKUP DATABASE`, specifies a database file or filegroup to include in a file backup, or specifies a read-only file or filegroup to include in a partial backup.

#### FILE = { *logical_file_name* | *@logical_file_name_var* }

The logical name of a file or a variable whose value equates to the logical name of a file that is to be included in the backup.

#### FILEGROUP = { *logical_filegroup_name* | *@logical_filegroup_name_var* }

The logical name of a filegroup or a variable whose value equates to the logical name of a filegroup that is to be included in the backup. Under the simple recovery model, a filegroup backup is allowed only for a read-only filegroup.

> **Note**
> Consider using file backups when the database size and performance requirements make a database backup impractical. The NUL device can be used to test the performance of backups, but shouldn't be used in production environments.

- *n*

  A placeholder that indicates that multiple files and filegroups can be specified in a comma-separated list. The number is unlimited.

For more information, see [Full File Backups (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/full-file-backups-sql-server) and [Back Up Files and Filegroups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-files-and-filegroups-sql-server).

#### READ_WRITE_FILEGROUPS [ , FILEGROUP = { *logical_filegroup_name* | *@logical_filegroup_name_var* } [ , ...*n* ] ]

Specifies a partial backup. A partial backup includes all the read/write files in a database: the primary filegroup and any read/write secondary filegroups, and also any specified read-only files or filegroups.

#### READ_WRITE_FILEGROUPS

Specifies that all read/write filegroups be backed up in the partial backup. If the database is read-only, READ_WRITE_FILEGROUPS includes only the primary filegroup.

> **Important**
> Explicitly listing the read/write filegroups by using `FILEGROUP` instead of READ_WRITE_FILEGROUPS creates a file backup.

- FILEGROUP = { *logical_filegroup_name* | *@logical_filegroup_name_var* }

  The logical name of a read-only filegroup or a variable whose value equates to the logical name of a read-only filegroup that is to be included in the partial backup. For more information, see "\<file_or_filegroup>," earlier in this article.

- *n*

  A placeholder that indicates that multiple read-only filegroups can be specified in a comma-separated list.

  For more information about partial backups, see [Partial Backups (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/partial-backups-sql-server).

#### TO \<backup_device> [ , ...*n* ]

Indicates that the accompanying set of [backup devices](<../backup_devices_sql_server/_index.md>) is either an unmirrored media set or the first of the mirrors within a mirrored media set (for which one or more `MIRROR TO` clauses are declared).

#### \<backup_device>

Specifies a logical or physical backup device to use for the backup operation.

#### { *logical_device_name* | *@logical_device_name_var* }

**Applies to:** SQL Server.

The logical name of the backup device to which the database is backed up. The logical name must follow the rules for identifiers. If supplied as a variable (*@logical_device_name_var*), the backup device name can be specified either as a string constant (*@logical_device_name_var* =  logical backup device name) or as a variable of any character string data type except for the **ntext** or **text** data types.

#### { DISK | TAPE | URL} = { '*physical_device_name*' | *@physical_device_name_var* | '*NUL*' }

**Applies to:** SQL Server.

Specifies a disk file or tape device, or a URL.

The URL format is used for creating backups to Microsoft Azure Blob Storage or S3-compatible object storage. For more information and examples, see:

- [SQL Server backup and restore with Azure Blob Storage](<../sql_server_backup_and_restore_with_microsoft.md>) and [Quickstart: SQL backup and restore to Azure Blob Storage](<../tutorial_sql_server_backup_and_restore_to_azu/_index.md>).
- Backup and restore to S3-compatible storage was introduced in SQL Server 2022 (16.x). Review [Back up and restore SQL Server with S3-compatible object storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-and-restore-with-s3-compatible-object-storage). Also review the option for [SQL Server back up to URL for S3-compatible object storage](<../sql_server_backup_to_url_s3_compatible_object/_index.md>).

You can back up to Microsoft Azure Blob Storage using a managed identity starting with:

- SQL Server 2025 (17.x): [Back up to URL with managed identity - SQL Server enabled by Azure Arc](<../backup_to_url.md>)
- SQL Server 2022 (16.x) CU 17 for SQL Server on Azure VMs: [Backup and restore to URL using managed identities](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/backup-restore-to-url-using-managed-identities)

> **Note**
> The NUL disk device discards all information sent to it and should only be used for testing. This isn't for production use.

> **Important**
> Starting with SQL Server 2012 (11.x) SP1 CU2 through SQL Server 2014 (12.x), you can only back up to a single device when backing up to URL for Azure Blob Storage. In order to back up to multiple devices when backing up to URL, you must use SQL Server 2016 (13.x) and later and you must use Shared Access Signature (SAS) tokens. For examples creating a Shared Access Signature, see [SQL Server backup to URL for Azure Blob Storage](<../sql_server_backup_to_url/_index.md>) and [Simplifying creation of SQL Credentials with Shared Access Signature (SAS) tokens on Azure Storage with PowerShell](https://learn.microsoft.com/en-us/archive/blogs/sqlcat/simplifying-creation-of-sql-credentials-with-shared-access-signature-sas-tokens-on-azure-storage-with-powershell).

A disk device doesn't have to exist before it's specified in a `BACKUP` statement. If the physical device exists and the `INIT` option isn't specified in the `BACKUP` statement, the backup is appended to the device.

The NUL device discards all input sent to this file, however the backup still marks all pages as backed up.

For more information, see [Backup Devices (SQL Server)](<../backup_devices_sql_server/_index.md>).

> **Note**
> The `TAPE` option will be removed in a future version of SQL Server. Avoid using this feature in new development work, and plan to modify applications that currently use this feature.

- *n*

  A placeholder that indicates that up to 64 backup devices might be specified in a comma-separated list.

#### MIRROR TO <backup_device> [ , ...*n* ]

Specifies a set of up to three secondary backup devices, each of which mirrors the backups devices specified in the `TO` clause. The `MIRROR TO` clause must specify the same type and number of the backup devices as the `TO` clause. The maximum number of `MIRROR TO` clauses is three.

This option is available only in the Enterprise edition of SQL Server.

> **Note**
> For `MIRROR TO = DISK`, `BACKUP` automatically determines the appropriate block size for disk devices based on the sector size of the disk. If the `MIRROR TO` disk is formatted with a different sector size than the disk specified as the primary backup device, the backup command fails. In order to mirror backups to devices that have different sector sizes, the `BLOCKSIZE` parameter must be specified, and should be set to the highest sector size among all the target devices. For more information about block size, see "`BLOCKSIZE`" later in this article.

#### \<backup_device>

See "\<backup_device>," earlier in this section.

- *n*

  A placeholder that indicates that up to 64 backup devices might be specified in a comma-separated list. The number of devices in the `MIRROR TO` clause must equal the number of devices in the `TO` clause.

  For more information, see [Media families in mirrored media sets](#media-families-in-mirrored-media-sets) later in this article.

- [ *next-mirror-to* ]

  A placeholder that indicates that a single `BACKUP` statement can contain up to three `MIRROR TO` clauses, in addition to the single `TO` clause.
