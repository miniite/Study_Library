---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url_s3_compatible_object/03_Supported_features"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server back up to URL for S3-compatible object storage - Supported features

[← Security](<02_Security.md>) · [Limitations →](<04_Limitations.md>) · section 3/5 of [SQL Server back up to URL for S3-compatible object storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn about the concepts, requirements, and components necessary for SQL Server to use the S3-compatible object storage as a backup destination.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

High-level overview of the supported features for `BACKUP` and `RESTORE`:

1. A single backup file can be up to 200,000 MiB per URL (with `MAXTRANSFERSIZE` set to 20 MB).
1. Backups can be striped across a maximum of 64 URLs.
1. Mirroring is supported, but only across S3 URLs. Mirroring using both URL and DISK or S3 and Azure Storage isn't supported.
1. Compression is supported and recommended.
1. Encryption is supported.
1. Restore from URL with S3-compatible object storage has no size limitation.
1. When you're restoring a database, the `MAXTRANSFERSIZE` is determined by value assigned during the backup phase.
1. URLs can be specified either in virtual host or path style format.
1. `WITH CREDENTIAL` is supported.
1. `REGION` is supported and the default value is `us-east-1`.
1. `MAXTRANSFERSIZE` ranges from 5 MB to 20 MB. 10 MB is the default value for the S3 connector.

### Supported backup and restore statements

| Statement | S3 Endpoint | Notes |
| --- | --- | --- |
| `BACKUP` | Yes | |
| `RESTORE` | Yes | |
| `RESTORE FILELISTONLY` | Yes | |
| `RESTORE HEADERONLY` | Yes | |
| `RESTORE LABELONLY` | Yes | |
| `RESTORE VERIFYONLY` | Yes | |
| `RESTORE REWINDONLY` | No | |

### Supported arguments for backup

| `WITH` options | S3 Endpoint | Notes |
| --- | --- | --- |
| `BLOCKSIZE` | Yes | `MAXTRANSFERSIZE` determines the Part size. |
| `BUFFERCOUNT` | Yes | |
| `COMPRESSION` | Yes | |
| `COPY_ONLY` | Yes |  |
| `CREDENTIAL` | Yes |  |
| `DESCRIPTION` | Yes |  |
| `DIFFERENTIAL` | Yes |  |
| `ENCRYPTION` | Yes |  |
| `FILE_SNAPSHOT` | No | |
| `MAXTRANSFERSIZE` | Yes | From 5 MB (5,242,880 Bytes) to 20 MB (20,971,520 Bytes), default value is 10 MB (10,485,760 Bytes).|
| `MEDIADESCRIPTION` | Yes |  |
| `MEDIANAME` | Yes |  |
| `MIRROR TO` | Yes | Only works with another URL, `MIRROR` with `URL` and `DISK` isn't supported. |
| `NAME` | Yes |  |
| `NOFORMAT` / `FORMAT` | Yes |  |
| `NOINIT` / `INIT` | No | Appending isn't supported. To overwrite a backup, use `WITH FORMAT`. |
| `NO_CHECKSUM` / `CHECKSUM` | Yes |  |
| `NO_TRUNCATE` | Yes |  |
| `REGION` | Yes | Default value is `us-east-1`. Must be used with `BACKUP_OPTIONS`.|
| `STATS` | Yes |  |

### Supported arguments for restore

| `WITH` options | S3 Endpoint | Notes |
| --- | --- | --- |
| `BLOCKSIZE` | Yes | `MAXTRANSFERSIZE` determines the Part size. |
| `BUFFERCOUNT` | No |   |
| `CHECKSUM` / `NO_CHECKSUM` | Yes |   |
| `CREDENTIAL` | Yes |  |
| `ENABLE_BROKER` / `ERROR_BROKER_CONVERSATIONS` / `NEW_BROKER` | Yes |  |
| `FILE` | No | Logical names not supported with `RESTORE FROM URL`. |
| `FILESTREAM` | Yes |  |
| `KEEP_CDC` | Yes |  |
| `KEEP_REPLICATION` | Yes |  |
| `LOADHISTORY` | Yes |  |
| `MAXTRANSFERSIZE` | No |   |
| `MEDIANAME` | Yes |  |
| `MEDIAPASSWORD` | No | Required for some backups taken in versions before SQL Server 2012. |
| `MOVE` | Yes |  |
| `PARTIAL` | Yes |  |
| `PASSWORD` | No | Required for some backups taken in versions before SQL Server 2012. |
| `RECOVERY` / `NORECOVERY` / `STANDBY` | Yes |  |
| `REGION` | Yes | Default value is `us-east-1`. Must be used with `RESTORE_OPTIONS`.|
| `REPLACE` | Yes |  |
| `RESTART` | Yes |  |
| `RESTRICTED_USER` | Yes |  |
| `REWIND` / `NOREWIND` | No |  |
| `STATS` | Yes |  |
| `STOP_ON_ERROR` / `CONTINUE_AFTER_ERROR` | Yes |  |
| `STOPAT` / `STOPATMARK` / `STOPBEFOREMARK` | Yes |  |
| `UNLOAD` / `NOUNLOAD` | No |  |

### Region

Your S3-compatible object storage provider can offer the ability to determine a specific region for the bucket location. The use of this optional parameter can provide more flexibility by specifying which region that particular bucket belongs to. This parameter requires the use of `WITH` together with either `BACKUP_OPTIONS` or `RESTORE_OPTIONS`. These options require the value to be declared in JSON format. This allows scenarios in which an S3-compatible storage provider can have the same universal URL but be distributed across several regions. In this case, the backup or restore command point to the specified regions without the need to change the URL.

If no value is declared, `us-east-1` is assigned as default.

Backup example:

```sql
WITH BACKUP_OPTIONS = '{"s3": {"region":"us-west-1"}}'
```

Restore example:

```sql
WITH RESTORE_OPTIONS = '{"s3": {"region":"us-west-1"}}'
```

### Linux support

SQL Server uses `WinHttp` to implement client of HTTP REST APIs it uses. It relies on OS certificate store for validations of the TLS certificates presented by the `http(s)` endpoint. However, SQL Server on Linux the CA must be placed on a predefined location to be created at `/var/opt/mssql/security/ca-certificates`, only the first 50 certificates can be stored and supported in this folder. The CA must be in place before SQL Server process is started.

SQL Server reads the certificates from the folder during startup and adds them to the trust store.

Only super user should be able to write in the folder, while the `mssql` user must be able to read.

## Unsupported features

- Back up to S3-compatible object storage with a nonsecure `http` URL isn't supported. Customers are responsible for setting up their S3 host with an `https` URL and this endpoint is validated by a certificate installed on the SQL Server OS host.
- Back up to S3-compatible object storage isn't supported in SQL Server Express and SQL Server Express with Advanced Services editions.
