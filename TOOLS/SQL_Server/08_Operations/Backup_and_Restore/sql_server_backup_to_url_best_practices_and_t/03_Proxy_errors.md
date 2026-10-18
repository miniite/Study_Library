---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url_best_practices_and_t/03_Proxy_errors"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting - Proxy errors

[← Troubleshoot backup to or restore from URL](<02_Troubleshoot_backup_to_or_restore.md>) · [Common errors and solutions →](<04_Common_errors_and_solutions.md>) · section 3/4 of [SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about best practices and troubleshooting tips for SQL Server backup and restores to Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you use Proxy Servers to access the internet, you might see the following issues:

### Connection throttling by proxy servers

Proxy servers might have settings that limit the number of connections per minute. Backup to URL is multithreaded and might exceed this limit. If this limit is exceeded, the proxy server closes the connection. To resolve this issue, change the proxy settings so SQL Server doesn't use the proxy. The following examples show error messages you might see in the error log:

```output
Write on "https://storageaccount.blob.core.windows.net/container/BackupAzurefile.bak" failed: Backup to URL received an exception from the remote endpoint. Exception Message: Unable to read data from the transport connection: The connection was closed.
```

```output
A nonrecoverable I/O error occurred on file "https://storageaccount.blob.core.windows.net/container/BackupAzurefile.bak:" Error could not be gathered from Remote Endpoint.

Msg 3013, Level 16, State 1, Line 2

BACKUP DATABASE is terminating abnormally.
```

```output
BackupIoRequest::ReportIoError: write failure on backup device 'https://storageaccount.blob.core.windows.net/container/BackupAzurefile.bak'. Operating system error Backup to URL received an exception from the remote endpoint. Exception Message: Unable to read data from the transport connection: The connection was closed.
```
