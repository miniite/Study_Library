---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/21_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Arguments

[← Syntax](<20_Syntax.md>) · [Limitations for SQL Managed Instance →](<22_Limitations_for_SQL_Managed_Instan.md>) · section 21/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 21/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### DATABASE

Specifies a complete database backup. During a database backup, Azure SQL Managed Instance backs up enough of the transaction log to produce a consistent database when the backup is restored.

> **Important**
> A database backup created on a managed instance can only be restored on another Azure SQL Managed Instance or to a SQL Server 2022 instance only. This is because SQL Managed Instance has a higher internal database version compared to other versions of SQL Server. For more information, review [Restore a SQL Managed Instance database backup to SQL Server 2022](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/restore-database-to-sql-server?view=azuresql-mi&preserve-view=true).

When you restore a backup created by `BACKUP DATABASE` (a *data backup*), the entire backup is restored. To restore from SQL Managed Instance automatic backups, see [Restore a database to an Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-managed-instance-get-started-restore?view=azuresql-mi&preserve-view=true).

#### { *database_name* | *@database_name_var* }

The database from which the complete database is backed up. If supplied as a variable (*@database_name_var*), this name can be specified either as a string constant (*@database_name_var* = *database name*) or as a variable of character string data type, except for the **ntext** or **text** data types.

For more information, see [Full File Backups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/full-file-backups-sql-server) and [Back Up Files and Filegroups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-files-and-filegroups-sql-server).

#### TO URL

Specifies the URL to use for the backup operation. The URL format is used for creating backups to the Microsoft Azure storage service.

> **Important**
> In order to back up to multiple devices when backing up to URL, you must use Shared Access Signature (SAS) tokens. For examples creating a Shared Access Signature, see [SQL Server Backup to URL](<../sql_server_backup_to_url/_index.md>) and [Simplifying creation of SQL Credentials with Shared Access Signature (SAS) tokens on Azure Storage with PowerShell](https://learn.microsoft.com/en-us/archive/blogs/sqlcat/simplifying-creation-of-sql-credentials-with-shared-access-signature-sas-tokens-on-azure-storage-with-powershell).

- *n*

  A placeholder that indicates that up to 64 backup devices might be specified in a comma-separated list.

### WITH options

Specifies options to be used with a backup operation.

#### ENCRYPTION

Used to specify encryption for a backup. You can specify an encryption algorithm to encrypt the backup with or specify `NO_ENCRYPTION` to not have the backup encrypted. Encryption is recommended practice to help secure backup files. The list of algorithms you can specify are:

- `AES_128`
- `AES_192`
- `AES_256`
- `TRIPLE_DES_3KEY`
- `NO_ENCRYPTION`

If you choose to encrypt, you also have to specify the encryptor using the encryptor options:

- `SERVER CERTIFICATE = <Encryptor_Name>`
- `SERVER ASYMMETRIC KEY = <Encryptor_Name>`

### Backup set options

#### COPY_ONLY

Specifies that the backup is a *copy-only backup*, which doesn't affect the normal sequence of backups. A copy-only backup is created independently of the Azure SQL Database automatic backups. For more information, see [Copy-Only Backups](<../copy_only_backups_sql_server.md>).

#### { COMPRESSION | NO_COMPRESSION }

Specifies whether [backup compression](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-compression-sql-server) is performed on this backup, overriding the server-level default.

The default behavior is no backup compression. But this default can be changed by setting the [backup compression default](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/view-or-configure-the-backup-compression-default-server-configuration-option) server configuration option. For information about viewing the current value of this option, see [View or Change Server Properties](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/view-or-change-server-properties-sql-server).

- COMPRESSION

  Explicitly enables backup compression.

- NO_COMPRESSION

  Explicitly disables backup compression.

#### DESCRIPTION = { '*text*' | *@text_variable* }

Specifies the free-form text describing the backup set. The string can have a maximum of 255 characters.

#### NAME = { *backup_set_name* | @_backup|*set_var* }

Specifies the name of the backup set. Names can have a maximum of 128 characters. If `NAME` isn't specified, it's blank.

#### MEDIADESCRIPTION = { *text* | *@text_variable* }

Specifies the free-form text description, maximum of 255 characters, of the media set.

#### MEDIANAME = { *media_name* | *@media_name_variable* }

Specifies the media name for the entire backup media set. The media name must be no longer than 128 characters, If `MEDIANAME` is specified, it must match the previously specified media name already existing on the backup volumes. If it isn't specified, or if the `SKIP` option is specified, there's no verification check of the media name.

#### BLOCKSIZE = { *blocksize* | *@blocksize_variable* }

Specifies the physical block size, in bytes. The supported sizes are 512, 1024, 2048, 4096, 8192, 16384, 32768, and 65536 (64 KB) bytes. The default is 65536 for tape devices and 512 otherwise. Typically, this option is unnecessary because `BACKUP` automatically selects a block size that is appropriate to the device. Explicitly stating a block size overrides the automatic selection of block size.

### Data transfer options

#### BUFFERCOUNT = { *buffercount* | *@buffercount_variable* }

Specifies the total number of I/O buffers to be used for the backup operation. You can specify any positive integer; however, large numbers of buffers might cause "out of memory" errors because of inadequate virtual address space in the Sqlservr.exe process.

The total space used by the buffers is determined by: `BUFFERCOUNT * MAXTRANSFERSIZE`.

> **Note**
> For important information about using the `BUFFERCOUNT` option, see the blog post [Incorrect BufferCount data transfer option can lead to OOM condition](https://learn.microsoft.com/en-us/archive/blogs/sqlserverfaq/incorrect-buffercount-data-transfer-option-can-lead-to-oom-condition).

#### MAXTRANSFERSIZE = { *maxtransfersize* | *@maxtransfersize_variable* }

Specifies the largest unit of transfer in bytes to be used between SQL Server and the backup media. The possible values are multiples of 65536 bytes (64 KB) ranging up to 4,194,304 bytes (4 MB).

| Command | Azure SQL Managed Instance<BR><BR>SQL Server 2022 or SQL Server 2025 update policy | Azure SQL Managed Instance<BR><BR>Always-up-to-date policy | 
|:--|:--|:--|:--|
| BACKUP TO URL - Azure | Dynamic, chosen by the service for automatic backups.<br><br>For COPY_ONLY backups: Default 1 MB, Max 100 MB | Dynamic, chosen by the service for automatic backups.<br><br>For COPY_ONLY backups: Default 1 MB, Max 100 MB|

For databases with [Transparent data encryption (TDE)](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) enabled with a single data file, the default `MAXTRANSFERSIZE` is 65536 (64 KB). For non-TDE encrypted databases the default `MAXTRANSFERSIZE` is 1048576 (1 MB) when using backup to `DISK`, and 65536 (64 KB) when using VDI or `TAPE`.

> **Note**
> `MAXTRANSFERSIZE` specifies the largest unit of transfer, and doesn't guarantee that every write operation transfers the specified largest size.
> `MAXTRANSFERSIZE` for write operations of striped transaction log backups is set to 64 KB.

### Error management options

These options allow you to determine whether backup checksums are enabled for the backup operation and whether the operation stops on encountering an error.

#### { NO_CHECKSUM | CHECKSUM }

Controls whether backup checksums are enabled.

- NO_CHECKSUM

  Explicitly disables the generation of backup checksums (and the validation of page checksums). This is the default behavior.

- CHECKSUM

  Specifies that the backup operation verifies each page for checksum and torn page, if enabled and available, and generate a checksum for the entire backup.

Using backup checksums might affect workload and backup throughput.

For more information, see [Possible Media Errors During Backup and Restore](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/possible-media-errors-during-backup-and-restore-sql-server).

#### { STOP_ON_ERROR | CONTINUE_AFTER_ERROR }

Controls whether a backup operation stops or continues after encountering a page checksum error.

- STOP_ON_ERROR

  Instructs `BACKUP` to fail if a page checksum doesn't verify. This is the default behavior.

- CONTINUE_AFTER_ERROR

  Instructs `BACKUP` to continue despite encountering errors such as invalid checksums or torn pages.

If you're unable to back up the tail of the log using the `NO_TRUNCATE` option when the database is damaged, you can attempt a [tail-log log backup](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/tail-log-backups-sql-server) by specifying `CONTINUE_AFTER_ERROR` instead of `NO_TRUNCATE`.

For more information, see [Possible Media Errors During Backup and Restore](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/possible-media-errors-during-backup-and-restore-sql-server).

### Compatibility options

#### RESTART

Has no effect. This option is accepted by the version for compatibility with previous versions of SQL Server.

### Monitoring options

#### STATS [ = *percentage* ]

Displays a message each time another *percentage* completes, and is used to gauge progress. If *percentage* is omitted, SQL Server displays a message after each 10 percent is completed.

The `STATS` option reports the percentage complete as of the threshold for reporting the next interval. This is at approximately the specified percentage; for example, with `STATS = 10`, if the amount completed is 40 percent, the option might display 43 percent. For large backup sets, this isn't a problem, because the percentage complete moves very slowly between completed I/O calls.
