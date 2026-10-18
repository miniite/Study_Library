---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url_s3_compatible_2ecf27/04_SQL_Server_on_Linux_support"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage-best-practices-and-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server back up to URL for S3-compatible object storage best practices and troubleshooting - SQL Server on Linux support

[← Backup stripe exceeding 100 GB](<03_Backup_stripe_exceeding_100_GB.md>) · [overview ↑](<_index.md>) · section 4/4 of [SQL Server back up to URL for S3-compatible object storage best practices and troubleshooting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about best practices and troubleshooting tips for SQL Server backup and restores to S3-compatible object storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage-best-practices-and-troubleshooting](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-s3-compatible-object-storage-best-practices-and-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server uses `WinHttp` to implement the client of HTTP REST APIs it uses. SQL Server relies on the OS certificate store for validation of the TLS certificates presented by the HTTPS endpoint. However, SQL Server on Linux delegates the certificate validation to SQLPAL, which validates the endpoints' HTTPS certificates with the certificate shipped with PAL. As a result, customer-provided self-signed certificates can't be used on Linux for HTTPS validation.

During backup/restore the customer gets the following error message on Linux:

```
Msg 3201, Level 16, State 1, Line 20
Cannot open backup device 's3://<endpoint>/<bucket>/testingDB.bak'. Operating system error 12175(failed to retrieve text for this error. Reason: 15105).
Msg 3013, Level 16, State 1, Line 20
BACKUP DATABASE is terminating abnormally.
```

To get past this problem, the following predefined location must be created: `/var/opt/mssql/security/ca-certificates`. Place self-signed certificates, or certificates not shipped with PAL in this location. SQL Server reads the certificates from the folder during startup and adds them to the PAL trust store.

Up to 50 files can be stored in this location. If the folder doesn't exist when SQL Server starts, the SQL Server error log shows:

```
2022-02-05 00:32:10.86 Server      Installing Client TLS certificates to the store.
2022-02-05 00:32:10.88 Server      Error searching first file in /var/opt/mssql/security/ca-certificates: 3(The system cannot find the path specified.)
```

## Object Lock - delete retention isn't supported

The SQL Server backup to S3-compatible object storage feature doesn't support Object Lock, also called the Delete Retention feature. Object Lock prevents files from being deleted or overwritten during the retention period.

The bucket and folder location targeted by your backup operation must not have Object Lock enabled. If this feature is enabled and configured in your S3-compatible object storage, the backup operation fails with the following message:

```output
Msg 3202, Level 16, State 1, Line 13
Write on 's3://<your-endpoint>/nonExistingBucket/AdventureWorks2022.bak' failed: 87 (The parameter is incorrect).
Msg 3013, Level 16, State 1, Line 13
BACKUP DATABASE is terminating abnormally.
```

## Related content

- [Back up and restore SQL Server with S3-compatible object storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-and-restore-with-s3-compatible-object-storage)
- [SQL Server back up to URL for S3-compatible object storage](<../sql_server_backup_to_url_s3_compatible_object/_index.md>)
- [BACKUP (Transact-SQL)](<../backup_transact_sql/_index.md>)
- [RESTORE Statements (Transact-SQL)](<../restore_statements_transact_sql/_index.md>)
