---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/02_Back_up_the_database_and_log_using"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# File-snapshot backups for database files in Azure - Back up the database and log using a file-snapshot backup

[← Use Azure snapshots to back up database files stored in Azure](<01_Use_Azure_snapshots_to_back_up_dat.md>) · [Delete a database file-snapshot backup set →](<03_Delete_a_database_file_snapshot_ba.md>) · section 2/5 of [File-snapshot backups for database files in Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - SQL Server file-snapshot backup uses Azure snapshots to speed up backups and restores of database files stored in Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-snapshot-backups-for-database-files-in-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example uses a file-snapshot backup to back up the `AdventureWorks2025` sample database to a URL.

```sql
-- To permit log backups, before the full database backup, modify the database

-- to use the full recovery model.
USE master;
GO

ALTER DATABASE AdventureWorks2025
    SET RECOVERY FULL;
GO

-- Back up the full AdventureWorks2025 database.
BACKUP DATABASE AdventureWorks2025
TO URL = 'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2025.bak'
WITH FILE_SNAPSHOT;
GO

-- Back up the AdventureWorks2025 log using a timestamp in the backup file name.
DECLARE @Log_Filename AS VARCHAR (300);

SET @Log_Filename = 'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2025_Log_'+
REPLACE (REPLACE (REPLACE (CONVERT (VARCHAR (40), GETDATE (), 120), '-','_'),':', '_'),' ', '_') + '.trn';

BACKUP LOG AdventureWorks2025
 TO URL = @Log_Filename WITH FILE_SNAPSHOT;
GO
```

## Restore from a SQL Server file-snapshot backup

The following example restores the `AdventureWorks2025` database by using a transaction log file-snapshot backup set, and shows a recovery operation. You can restore a database from a single transaction log file-snapshot backup set.

```sql
RESTORE DATABASE AdventureWorks2025 FROM URL = 'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2025_2026_05_18_16_00_00.trn'
    WITH RECOVERY, REPLACE;
GO
```

## Restore from a SQL Server file-snapshot backup to a point in time

The following example uses two transaction log file-snapshot backup sets to restore the `AdventureWorks2025` database to its state at a specified point in time, and shows a recovery operation.

```sql
RESTORE DATABASE AdventureWorks2025
    FROM URL = 'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2025_2026_05_18_16_00_00.trn'
    WITH NORECOVERY,
         REPLACE;
GO

RESTORE LOG AdventureWorks2025
    FROM URL = 'https://<mystorageaccountname>.blob.core.windows.net/<mycontainername>/AdventureWorks2025_2026_05_18_18_00_00.trn'
    WITH RECOVERY,
         STOPAT = 'May 18, 2026 5:35 PM';
GO
```
