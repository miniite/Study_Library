---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url_best_practices_and_t/02_Troubleshoot_backup_to_or_restore"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting - Troubleshoot backup to or restore from URL

[← Manage backups](<01_Manage_backups.md>) · [Proxy errors →](<03_Proxy_errors.md>) · section 2/4 of [SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about best practices and troubleshooting tips for SQL Server backup and restores to Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following tips to troubleshoot errors when you back up to or restore from Azure Blob Storage.

To avoid errors from unsupported options or limitations, review the limitations and the supported options for the `BACKUP` and `RESTORE` commands in [SQL Server backup and restore with Azure Blob Storage](<../sql_server_backup_and_restore_with_microsoft.md>).

### Initialization failed

Parallel backups to the same blob cause one of the backups to fail with an **Initialization failed** error.

### The request could not be performed because of an I/O device error

Consider `COMPRESSION`, `MAXTRANSFERSIZE`, `BLOCKSIZE`, and multiple URL arguments when backing up large databases. See [Backing up a VLDB to Azure Blob Storage](https://learn.microsoft.com/en-us/archive/blogs/sqlcat/backing-up-a-vldb-to-azure-blob-storage).

The error:

```output
Msg 3202, Level 16, State 1, Line 1
Write on "https://mystorage.blob.core.windows.net/mycontainer/TestDbBackupSetNumber2_0.bak" failed:
1117(The request could not be performed because of an I/O device error.)
Msg 3013, Level 16, State 1, Line 1
BACKUP DATABASE is terminating abnormally.
```

An example resolution:

```sql
BACKUP DATABASE TestDb
TO URL = 'https://mystorage.blob.core.windows.net/mycontainer/TestDbBackupSetNumber2_0.bak',
   URL = 'https://mystorage.blob.core.windows.net/mycontainer/TestDbBackupSetNumber2_1.bak',
   URL = 'https://mystorage.blob.core.windows.net/mycontainer/TestDbBackupSetNumber2_2.bak'
WITH COMPRESSION,
     MAXTRANSFERSIZE = 4194304,
     BLOCKSIZE = 65536;
```

### Message Filemark on device is not aligned

When restoring from a compressed backup, you might see the following error:

```output
SqlException 3284 occurred. Severity: 16 State: 5
Message Filemark on device 'https://mystorage.blob.core.windows.net/mycontainer/TestDbBackupSetNumber2_0.bak' is not aligned.
Re-issue the Restore statement with the same blocksize used to create the backupset: '65536' looks like a possible value.
```

To solve this error, reissue the `RESTORE` statement with `BLOCKSIZE = 65536`.

### Failed backup activity can result in blobs with active leases

Error during backup due to blobs that have active lease on them:
`Failed backup activity can result in blobs with active leases.`

If you retry a backup statement, the backup operation might fail with an error similar to the following output:

```output
Backup to URL received an exception from the remote endpoint. Exception Message:
The remote server returned an error: (412) There is currently a lease on the blob and no lease ID was specified in the request.
```

If you try to run a restore statement on a backup blob file that has an active lease, the restore operation fails with an error similar to the following message:

```output
Exception Message: The remote server returned an error: (409) Conflict.
```

When this error occurs, delete the blob files. For more information about this scenario and how to correct this problem, see [Delete backup blob files with active leases](<../deleting_backup_blob_files_with_active_leases.md>).

### OS error 50: The request is not supported

When backing up a database, you might see error `Operating system error 50(The request is not supported.)` for the following reasons:

- The specified storage account isn't General Purpose V1/V2.
- The shared access signature (SAS) token has a `?` symbol at the beginning. If so, remove the symbol.
- You can't connect to the storage account from the current machine by using Storage Explorer or SQL Server Management Studio (SSMS).
- The policy assigned to the SAS token expired. Create a new policy by using Azure Storage Explorer, and either create a new SAS token by using the policy or alter the credential and try backing up again.
- The root certificate is missing in Trusted Root Certification store. For more information, see [Azure Root Certificate Authorities](https://learn.microsoft.com/en-us/azure/security/fundamentals/azure-ca-details?tabs=root-and-subordinate-cas-list#certificate-authority-details).

### Authentication errors

Backing up to or restoring from Azure Blob Storage requires a credential that stores the authentication information. SQL Server 2016 (13.x) and later versions use a shared access signature (SAS) token, and the SQL Server Database Engine matches the credential to the container URL automatically.

Failures related to credentials might produce the following error messages:

| Error number | Message |
| --- | --- |
| 3288 | `Credential name <mycredential> does not exist or user does not have permission to access it.` |
| 3289 | `A Backup device of type URL was specified without a Credential, Backup/Restore operation cannot proceed.` |

To avoid this issue, create the credential if it doesn't exist. For example:

```sql
IF NOT EXISTS (SELECT *
    FROM sys.credentials
    WHERE name = 'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>')
CREATE CREDENTIAL [https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>]
    WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
    SECRET = '<SAS_TOKEN>';
```

The credential exists, but the login that runs the backup command doesn't have permissions to access the credentials. Use an account in the **db_backupoperator** fixed database role with *Alter any credential* permissions.

The information stored in the credential must match the property values of the Azure storage account you're using in the backup and restore operations.
