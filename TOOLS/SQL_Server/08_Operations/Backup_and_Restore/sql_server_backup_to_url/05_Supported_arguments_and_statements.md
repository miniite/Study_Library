---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url/05_Supported_arguments_and_statements"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Azure Blob Storage - Supported arguments and statements in Azure Blob Storage

[← Limitations of backup/restore to Azure Blob Storage](<04_Limitations_of_backup_restore_to_A.md>) · [Back up with SSMS →](<06_Back_up_with_SSMS.md>) · section 5/8 of [SQL Server backup to URL for Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the Azure Blob Storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

<a id="Support"></a>

### Support for backup/restore statements in Azure Blob Storage

| Backup/Restore Statement | Supported | Exceptions | Comments |
| --- | --- | --- | --- |
| `BACKUP` | Yes | `BLOCKSIZE` and `MAXTRANSFERSIZE` are supported for block blobs. They aren't supported for page blobs. | `BACKUP` to a block blob requires a Shared Access Signature saved in a SQL Server credential. `BACKUP` to page blob requires the storage account key saved in a SQL Server credential, and requires the `WITH CREDENTIAL` argument to be specified. |
| `RESTORE` | Yes | | Requires a SQL Server credential to be defined, and requires the `WITH CREDENTIAL` argument to be specified if the SQL Server credential is defined using the storage account key as the secret |
| `RESTORE FILELISTONLY` | Yes | | Requires a SQL Server credential to be defined, and requires the `WITH CREDENTIAL` argument to be specified if the SQL Server credential is defined using the storage account key as the secret |
| `RESTORE HEADERONLY` | Yes | | Requires a SQL Server credential to be defined, and requires the `WITH CREDENTIAL` argument to be specified if the SQL Server credential is defined using the storage account key as the secret |
| `RESTORE LABELONLY` | Yes | | Requires a SQL Server credential to be defined, and requires the `WITH CREDENTIAL` argument to be specified if the SQL Server credential is defined using the storage account key as the secret |
| `RESTORE VERIFYONLY` | Yes | | Requires a SQL Server credential to be defined, and requires the `WITH CREDENTIAL` argument to be specified if the SQL Server credential is defined using the storage account key as the secret |
| `RESTORE REWINDONLY` | No | | |

For syntax and general information about backup statements, see [BACKUP](<../backup_transact_sql/_index.md>).

For syntax and general information about restore statements, see [RESTORE Statements](<../restore_statements_transact_sql/_index.md>).

### Support for backup arguments in Azure Blob Storage

| Argument | Supported | Exception | Comments |
| --- | --- | --- | --- |
| `DATABASE` | Yes | | |
| `LOG` | Yes | | |
| | | | |
| `TO` (`URL`) | Yes | Unlike `DISK` and `TAPE`, URL doesn't support specifying or creating a logical name. | This argument is used to specify the URL path for the backup file. |
| `MIRROR TO` | Yes | | |
| **`WITH` options:** | | | |
| `CREDENTIAL` | Yes | | `WITH CREDENTIAL` is only supported when using `BACKUP TO URL` option to back up to Azure Blob Storage and only if the SQL Server credential is defined using the storage account key as the secret |
| `FILE_SNAPSHOT` | Yes | | |
| `ENCRYPTION` | Yes | | When the `WITH ENCRYPTION` argument is specified, SQL Server File-Snapshot Backup ensures that the entire database was TDE-encrypted before taking the backup and, if so, encrypts the file-snapshot backup file itself using the algorithm specified for TDE on the database. If all data in the database in the entire database isn't encrypted, the backup fails (for example, the encryption process isn't yet complete). |
| `DIFFERENTIAL` | Yes | | |
| `COPY_ONLY` | Yes | | |
| `COMPRESSION`&#124;`NO_COMPRESSION` | Yes | Not supported for file-snapshot backup | |
| `DESCRIPTION` | Yes | | |
| `NAME` | Yes | | |
| `EXPIREDATE` &#124; `RETAINDAYS` | No | | |
| `NOINIT` &#124; `INIT` | No | | Appending to blobs isn't possible. To overwrite a backup, use the `WITH FORMAT` argument. However, when using file-snapshot backups (using the `WITH FILE_SNAPSHOT` argument), the `WITH FORMAT` argument isn't permitted to avoid leaving orphaned file-snapshots that were created with the original backup. |
| `NOSKIP` &#124; `SKIP` | No | | |
| `NOFORMAT` &#124; `FORMAT` | Yes | | A backup taken to an existing blob fails unless `WITH FORMAT` is specified. The existing blob is overwritten when `WITH FORMAT` is specified. However, when using file-snapshot backups (using the `WITH FILE_SNAPSHOT` argument), the `FORMAT` argument isn't permitted to avoid leaving orphaned file-snapshots that were created with the original file-snapshot backup. However, when using file-snapshot backups (using the `WITH FILE_SNAPSHOT` argument), the `WITH FORMAT` argument isn't permitted to avoid leaving orphaned file-snapshots that were created with the original backup. |
| `MEDIADESCRIPTION` | Yes | | |
| `MEDIANAME` | Yes | | |
| `BLOCKSIZE` | Yes | Not supported for page blob. Supported for block blob. | Recommend `BLOCKSIZE=65536` to optimize use of the 50,000 blocks allowed in a block blob. |
| `BUFFERCOUNT` | Yes | | |
| `MAXTRANSFERSIZE` | Yes | Not supported for page blob. Supported for block blob. | Default is 1048576. The value can range up to 4 MB in increments of 65,536 bytes.<br /><br />Recommend `MAXTRANSFERSIZE=4194304` to optimize use of the 50,000 blocks allowed in a block blob. |
| `NO_CHECKSUM` &#124; `CHECKSUM` | Yes | | |
| `STOP_ON_ERROR` &#124; `CONTINUE_AFTER_ERROR` | Yes | | |
| `STATS` | Yes | | |
| `REWIND` &#124; `NOREWIND` | No | | |
| `UNLOAD` &#124; `NOUNLOAD` | No | | |
| `NORECOVERY` &#124; `STANDBY` | Yes | | |
| `NO_TRUNCATE` | Yes | | |

For more information about backup arguments, see [BACKUP](<../backup_transact_sql/_index.md>).

### Support for restore arguments in Azure Blob Storage

| Argument | Supported | Exceptions | Comments |
| --- | --- | --- | --- |
| `DATABASE` | Yes | | |
| `LOG` | Yes | | |
| `FROM` (`URL`) | Yes | | The `FROM URL` argument is used to specify the URL path for the backup file. |
| **`WITH` options:** | | | |
| `CREDENTIAL` | Yes | | `WITH CREDENTIAL` is only supported when using `RESTORE FROM URL` option to restore from Azure Blob Storage. |
| `PARTIAL` | Yes | | |
| `RECOVERY` &#124; `NORECOVERY` &#124; `STANDBY` | Yes | | |
| `LOADHISTORY` | Yes | | |
| `MOVE` | Yes | | |
| `REPLACE` | Yes | | |
| `RESTART` | Yes | | |
| `RESTRICTED_USER` | Yes | | |
| `FILE` | No | | |
| `PASSWORD` | Yes | | |
| `MEDIANAME` | Yes | | |
| `MEDIAPASSWORD` | Yes | | |
| `BLOCKSIZE` | Yes | | |
| `BUFFERCOUNT` | No | | |
| `MAXTRANSFERSIZE` | No | | |
| `CHECKSUM` &#124; `NO_CHECKSUM` | Yes | | |
| `STOP_ON_ERROR` &#124; `CONTINUE_AFTER_ERROR` | Yes | | |
| `FILESTREAM` | Yes | Not supported for snapshot backup | |
| `STATS` | Yes | | |
| `REWIND` &#124; `NOREWIND` | No | | |
| `UNLOAD` &#124; `NOUNLOAD` | No | | |
| `KEEP_REPLICATION` | Yes | | |
| `KEEP_CDC` | Yes | | |
| `ENABLE_BROKER` &#124; `ERROR_BROKER_CONVERSATIONS` &#124; `NEW_BROKER` | Yes | | |
| `STOPAT` &#124; `STOPATMARK` &#124; `STOPBEFOREMARK` | Yes | | |

For more information about Restore arguments, see [RESTORE Statements - Arguments](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-arguments-transact-sql).

<a id="BackupTaskSSMS"></a>
