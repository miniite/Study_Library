---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url_best_practices_and_t/04_Common_errors_and_solutions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting - Common errors and solutions

[← Proxy errors](<03_Proxy_errors.md>) · [overview ↑](<_index.md>) · section 4/4 of [SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about best practices and troubleshooting tips for SQL Server backup and restores to Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Issue | Solution |
| --- | --- |
| **Error 3063**: `Write to backup block blob device https://storageaccount/container/name.bak failed. Device has reached its limit of allowed blocks.` | To fix this issue for full or differential backups, [stripe your backup](https://learn.microsoft.com/en-us/archive/blogs/sqlcat/backing-up-a-vldb-to-azure-blob-storage) target with multiple files. For all backup types, use the following parameters in the backup command: `COMPRESSION, MAXTRANSFERSIZE = 4194304, BLOCKSIZE = 65536`. This error can also occur if the backup reaches the maximum supported size. For example, in SQL Server 2022 (16.x) and earlier versions, the maximum backup size is 12.8 TB, calculated as 64 stripes × 50,000 blocks × a 4-MB `MAXTRANSFERSIZE`. |
| **Error 3035**: Differential backup fails for one or multiple databases. | This error occurs if you configured [Azure Backup](https://learn.microsoft.com/en-us/azure/backup/backup-overview) to back up SQL databases or a virtual machine (VM) snapshot, which doesn't create a copy-only backup, causing your maintenance plan or SQL agent job on-demand backups to fail. To fix this issue, [add these registry keys](https://learn.microsoft.com/en-us/azure/backup/backup-azure-vms-troubleshoot#troubleshoot-vm-snapshot-issues) to the VMs hosting SQL Server instances at the registry key `[HKEY_LOCAL_MACHINE\SOFTWARE\MICROSOFT\BCDRAGENT]` and add `"USEVSSCOPYBACKUP"="TRUE"`. |
| **Error 3201**: `Cannot open backup device '<url>'. Operating system error 50(The request is not supported.)` | Regenerate the SAS token by using Storage Explorer: In Azure Storage Explorer, [create a new policy](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-storage-explorer#manage-access-policies) and a new SAS token from that policy. [Re-create the credential](<../sql_server_backup_to_url/_index.md>) by using the new SAS token and try the backup again. For more information, see [known issues with BACKUP TO URL](#troubleshooting-backup-to-or-restore-from-url). Ensure your network security group (NSG) or firewall allows inbound and outbound connection on ports 1433 and 443. |
| **Error 3290**: `Backup to URL received an exception from the remote endpoint. Exception Message: The remote name could not be resolved.` | You see this message if an incorrect credential, secret, or SAS key was used to configure the backup. Drop the credential and recreate it. For SQL Server 2016 (13.x) and later versions, [use SAS](<../sql_server_backup_to_url/_index.md>). |
| **Error 3290**: `Backup to URL received an exception from the remote endpoint. Exception Message: The remote server returned an error: (400) Bad Request.` | To resolve, change the minimum TLS version for the storage account to 1.0 (**Storage Account** > **Configuration** > **Minimum TLS Version**). |
| **Exception Message**: `The remote server returned an error: (412) There is currently a lease on the blob and no lease ID was specified in the request.` | In Azure Storage Explorer, identify the 1-TB blobs, [break the lease, delete the blob](<../deleting_backup_blob_files_with_active_leases.md#manage-orphaned-blobs>), and retry the backup operation. |
| **Error**: `The remote server returned an error: (403) Forbidden.` | Recreate the storage account, credential, and SAS token to resolve the problem. |
| **Backup failed when using a maintenance plan.** | Maintenance plans can fail intermittently. Run the equivalent backup directly with T-SQL. If the T-SQL backup succeeds, schedule it as a SQL Server Agent job instead of using a maintenance plan. |
| **Backup failed due to VM limits reached.** | If you receive errors that the disk IOPS/VM limit was reached, backups might slow down or fail. To monitor IOPS/VM limits, use [Azure Monitor Metrics](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-metrics) and resize the VM/disk, if necessary, to fix the problem. |

## Related content

- [Restoring From Backups Stored in Microsoft Azure](<../restoring_from_backups_stored_in_microsoft_az.md>)
- [BACKUP (Transact-SQL)](<../backup_transact_sql/_index.md>)
- [RESTORE Statements (Transact-SQL)](<../restore_statements_transact_sql/_index.md>)
