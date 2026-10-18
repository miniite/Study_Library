---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/04_Arguments_WITH_options"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Arguments - WITH options

[← Arguments](<03_Arguments.md>) · [Arguments - Backup set options →](<05_Arguments_Backup_set_options.md>) · section 4/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Specifies options to be used with a backup operation.

#### CREDENTIAL

**Applies to:** SQL Server.

Used only when creating a backup to Azure Blob Storage or S3-compatible object storage.

#### FILE_SNAPSHOT

**Applies to**: SQL Server 2016 (13.x) and later versions.

Used to create an Azure snapshot of the database files when all of the SQL Server database files are stored using the Azure Blob Storage. For more information, see [SQL Server data files in Microsoft Azure](<../../Azure_and_Hybrid/sql_server_data_files_in_microsoft_azure/_index.md>). SQL Server Snapshot Backup takes Azure snapshots of the database files (data and log files) at a consistent state. A consistent set of Azure snapshots make up a backup and are recorded in the backup file. The only difference between `BACKUP DATABASE TO URL WITH FILE_SNAPSHOT` and `BACKUP LOG TO URL WITH FILE_SNAPSHOT` is that the latter also truncates the transaction log while the former doesn't. With SQL Server Snapshot Backup, after the initial full backup that is required by SQL Server to establish the backup chain, only a single transaction log backup is required to restore a database to the point in time of the transaction log backup. Furthermore, only two transaction log backups are required to restore a database to a point in time between the time of the two transaction log backups.

#### DIFFERENTIAL

Used only with `BACKUP DATABASE`, specifies that the database or file backup should consist only of the portions of the database or file changed since the last full backup. A differential backup usually takes up less space than a full backup. Use this option so that all individual log backups performed since the last full backup don't have to be applied.

> **Note**
> By default, `BACKUP DATABASE` creates a full backup.

For more information, see [Differential backups (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/differential-backups-sql-server).

#### ENCRYPTION

Used to specify encryption for a backup. You can specify an encryption algorithm to encrypt the backup with or specify `NO_ENCRYPTION` to not have the backup encrypted. Encryption is recommended practice to help secure backup files. The list of algorithms you can specify are:

- `AES_128`
- `AES_192`
- `AES_256`
- `TRIPLE_DES_3KEY`
- `NO_ENCRYPTION`

If you choose to encrypt, you also have to specify the encryptor using the encryptor options:

- `SERVER CERTIFICATE` = Encryptor_Name
- `SERVER ASYMMETRIC KEY` = Encryptor_Name

The `SERVER CERTIFICATE` and `SERVER ASYMMETRIC KEY` are a certificate and an asymmetric key created in `master` database. For more information, see [CREATE CERTIFICATE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-certificate-transact-sql) and [CREATE ASYMMETRIC KEY](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-asymmetric-key-transact-sql) respectively.

> **Warning**
> When encryption is used with the `FILE_SNAPSHOT` argument, the metadata file itself is encrypted using the specified encryption algorithm and the system verifies that [Transparent data encryption (TDE)](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption) was completed for the database. No additional encryption happens for the data itself. The backup fails if the database wasn't encrypted or if the encryption wasn't completed before the backup statement was issued.
