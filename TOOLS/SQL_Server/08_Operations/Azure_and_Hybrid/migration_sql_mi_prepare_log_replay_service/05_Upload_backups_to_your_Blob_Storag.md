---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/migration_sql_mi_prepare_log_replay_service/05_Upload_backups_to_your_Blob_Storag"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Prepare environment for LRS migration - SQL Server migration in Azure Arc - Upload backups to your Blob Storage account

[← Grant permissions to Azure Blob Storage](<04_Grant_permissions_to_Azure_Blob_St.md>) · [Limitations →](<06_Limitations.md>) · section 5/6 of [Prepare environment for LRS migration - SQL Server migration in Azure Arc](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Prepare your SQL Server instance enabled by Azure Arc for migration to Azure SQL Managed Instance by using the Log Replay Service.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service](https://learn.microsoft.com/en-us/sql/sql-server/azure-arc/migration-sql-mi-prepare-log-replay-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When your blob container is ready and you've confirmed that your SQL managed instance can access the container, you can begin uploading your backups to your Azure Blob Storage account. When all of your backups are uploaded to your storage account, you're ready to proceed with the migration.

To upload your backups to Azure:
- [Take backups on a SQL Server instance](#take-backups-on-a-sql-server-instance).
- [Copy your backups to your Blob Storage account](#copy-backups-to-your-blob-storage-account).
- Alternatively, SQL Server 2025 (17.x) on Windows Server introduces managed identity support for [backups directly to URL](<../../Backup_and_Restore/backup_to_url.md>). To [backup directly to URL for SQL Server 2022 and earlier](<../../Backup_and_Restore/sql_server_backup_to_url/_index.md>), you must use a SAS token. To use a managed identity with SQL Server 2022 and earlier, copy your backups to your Blob Storage account by using [AzCopy](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-authorize-managed-identity). The only exception is if you're migrating from SQL Server on Azure VMs, which supports backup directly to URL with managed identity authentication starting with [SQL Server 2022 CU 17](https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/backup-restore-to-url-using-managed-identities).

Consider the following best practices:
- Take backups with `COMPRESSION` and `CHECKSUM` options to reduce the size of backup files and to prevent migrating a corrupt database.
- Take backups in smaller batches.
- Use parallel upload threads.
- Make the last backup file as small as possible.
- To migrate multiple databases by using the same Azure Blob Storage container, place all backup files for an individual database into a separate folder inside the container. Use flat-file structure for each database folder. Nesting folders inside database folders isn't supported.

### Take backups on a SQL Server instance

The steps in this section show you how to back up locally, but it's also possible to [back up directly to URL](<../../Backup_and_Restore/sql_server_backup_to_url/_index.md>).

Set databases that you want to migrate to the full recovery model to allow log backups. 

```sql
-- To permit log backups, before the full database backup, modify the database to use the full recovery
USE master;

ALTER DATABASE SampleDB
SET RECOVERY FULL;
GO
```

If you don't already have existing backups, then to manually make full, differential, and log backups of your database to local storage, use the following sample T-SQL scripts. `CHECKSUM` isn't required, but it's recommended to prevent migrating a corrupt database, and for faster restore times.

The following example takes a full database backup to the local disk:

```sql
-- Take full database backup to local disk
BACKUP DATABASE [SampleDB]
    TO DISK = 'C:\BACKUP\SampleDB_full.bak'
    WITH INIT, COMPRESSION, CHECKSUM;
GO
```

The following example takes a differential backup to the local disk:

```sql
-- Take differential database backup to local disk
BACKUP DATABASE [SampleDB]
    TO DISK = 'C:\BACKUP\SampleDB_diff.bak'
    WITH DIFFERENTIAL, COMPRESSION, CHECKSUM;
GO
```

The following example takes a transaction log backup to the local disk:

```sql
-- Take transactional log backup to local disk
BACKUP LOG [SampleDB]
    TO DISK = 'C:\BACKUP\SampleDB_log.trn'
    WITH COMPRESSION, CHECKSUM;
GO
```

### Copy backups to your Blob Storage account

After your backups are ready, and you want to start migrating databases to a SQL managed instance by using LRS, use the following approaches to copy existing backups to your Blob Storage account:

- Download and install [AzCopy](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10).
- Download and install [Azure Storage Explorer](https://learn.microsoft.com/en-us/azure/vs-azure-tools-storage-manage-with-storage-explorer?tabs=windows).
- Use [Storage Explorer in the Azure portal](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal?source=recommendations).

> **Note**
> To migrate multiple databases by using the same Azure Blob Storage container, place all backup files for an individual database into a separate folder inside the container. Use flat-file structure for each database folder. Nesting folders inside database folders isn't supported.
