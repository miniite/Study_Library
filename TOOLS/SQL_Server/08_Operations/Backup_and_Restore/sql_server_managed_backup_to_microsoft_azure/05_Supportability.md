---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_managed_backup_to_microsoft_azure/05_Supportability"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server managed backup to Microsoft Azure - Supportability

[← Backup strategy](<04_Backup_strategy.md>) · [Related content →](<06_Related_content.md>) · section 5/6 of [SQL Server managed backup to Microsoft Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - SQL Server Managed Backup to Microsoft Azure manages and automates SQL Server backups to Microsoft Azure Blob storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following support limitations and considerations are specific to SQL Server:

- Backup of `master`, `model`, and `msdb` system databases is supported. Backup of `tempdb` isn't supported.

- All recovery models are supported (Full, Bulk-logged, and Simple).

- SQL Server managed backup to Microsoft Azure agent only supports database full and log backups. File backup automation isn't supported.

- The Microsoft Azure Blob Storage is the only supported backup storage option. Backups to disk or tape aren't supported.

- SQL Server managed backup to Microsoft Azure uses the Backup to Block Blob feature. The maximum size of a block blob is 200 GB. But by utilizing striping, the maximum size of an individual backup can be up to 12 TB. If your backup requirements exceed this limit, consider using compression, and test the backup file size before setting up SQL Server managed backup to Microsoft Azure. You can either test by backing up to a local disk or manually backing up to Microsoft Azure storage using the `BACKUP TO URL` Transact-SQL statement. For more information, see [SQL Server backup to URL for Azure Blob Storage](<../sql_server_backup_to_url/_index.md>).

- SQL Server managed backup to Microsoft Azure might have some limitations when it's configured with other technologies supporting backup, high availability, or disaster recovery.

- Backups of databases in an availability group are [copy-only backups](<../copy_only_backups_sql_server.md>).

- If you're offloading your managed backups to a secondary replica of an Always On availability group, the secondary replica must be set to **Readable** for managed backups to stripe multiple files.

- SQL Server managed backup isn't supported with proxy servers.

- Managed backups aren't supported by the Web edition of SQL Server.

  > **Note**
  > Web edition isn't available in SQL Server 2025 (17.x) and later versions.
