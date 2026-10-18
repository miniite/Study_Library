---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_backup_to_url_best_practices_and_t/01_Manage_backups"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting - Manage backups

[← overview](<_index.md>) · [Troubleshoot backup to or restore from URL →](<02_Troubleshoot_backup_to_or_restore.md>) · section 1/4 of [SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about best practices and troubleshooting tips for SQL Server backup and restores to Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following list includes general recommendations to manage backups:

- Use a unique file name for every backup to prevent accidentally overwriting the blobs.

- When you create a container, set the access level to **private** so only users or accounts that can provide the required authentication information can read or write the blobs in the container.

- For SQL Server databases on an instance of SQL Server running in an Azure Virtual Machine, use a storage account in the same region as the virtual machine to avoid data transfer costs between regions. Using the same region also ensures optimal performance for backup and restore operations.

- Failed backup activity can result in an invalid backup file. Periodically identify failed backups and delete the blob files. For more information, see [Delete backup blob files with active leases](<../deleting_backup_blob_files_with_active_leases.md>).

- Use the `WITH COMPRESSION` option to minimize storage costs and storage transaction costs, and to reduce backup time.

- Set the `MAXTRANSFERSIZE` and `BLOCKSIZE` arguments to the values described in [SQL Server backup to URL for Azure Blob Storage](<../sql_server_backup_to_url/_index.md>).

- You can back up to block blobs with every storage redundancy (for example, LRS, ZRS, GRS, RA-GRS, and RA-GZRS).

## Handle large files

The SQL Server backup operation uses multiple threads to optimize data transfer to Azure Blob Storage. However, performance depends on factors such as ISV bandwidth and database size. If you plan to back up large databases or filegroups from an on-premises SQL Server database, test throughput first. The Azure [SLA for Storage](https://azure.microsoft.com/support/legal/sla/storage/v1_0/) has maximum processing times for blobs to consider.

Use the `WITH COMPRESSION` option recommended in the [Manage Backups](#manage-backups) section when you back up large files.

<a id="troubleshooting-backup-to-or-restore-from-url"></a>
