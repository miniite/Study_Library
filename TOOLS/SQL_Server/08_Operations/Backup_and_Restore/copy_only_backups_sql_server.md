---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/copy_only_backups_sql_server"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/copy-only-backups-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy-only backups

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/copy-only-backups-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - A copy-only backup is a SQL Server backup that is independent of the sequence of SQL Server backups. It doesn't affect how later backups are restored.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/copy-only-backups-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/copy-only-backups-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

A *copy-only backup* is a SQL Server backup that is independent of the sequence of conventional SQL Server backups. Usually, taking a backup changes the database and affects how later backups are restored. However, occasionally, it's useful to take a backup for a special purpose without affecting the overall backup and restore procedures for the database. Copy-only backups serve this purpose.

## Types of copy-only backups

The types of copy-only backups are as follows:

### Copy-only full backups (all recovery models)

- A copy-only *full* backup can't serve as a differential base or differential backup and doesn't affect the differential base.

- Restoring a copy-only full backup is the same as restoring any other full backup.

### Copy-only log backups (full recovery model and bulk-logged recovery model only)

- A copy-only *log* backup preserves the existing log archive point and, therefore, doesn't affect the sequencing of regular log backups. Copy-only log backups are typically unnecessary. Instead, you can create a new routine log backup, and restore that backup (using the `WITH NORECOVERY` option) together with any previous log backups that are required for the restore sequence.

  A copy-only log backup can sometimes be useful for performing an online restore. For more information, follow the instructions in the article [Example: Online restore of a read-write file (full recovery model)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/example-online-restore-of-a-read-write-file-full-recovery-model), using the copy-only backup files instead.

- The transaction log is never truncated after a copy-only backup.

## Remarks

Copy-only backups are recorded in the `is_copy_only` column of the [backupset](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/backupset-transact-sql) table.

In Azure SQL Managed Instance, copy-only backups can't be created for a database encrypted with [service-managed Transparent Data Encryption (TDE)](https://learn.microsoft.com/en-us/azure/sql-database/transparent-data-encryption-azure-sql?tabs=azure-portal#service-managed-transparent-data-encryption). Service-managed TDE uses internal key for encryption of data, and that key can't be exported, so you couldn't restore the backup anywhere else. Consider using [customer-managed TDE](https://learn.microsoft.com/en-us/azure/sql-database/transparent-data-encryption-byok-azure-sql) instead to be able to create copy-only backups of encrypted databases, but make sure to have encryption key available for later restore.

## Create a copy-only backup

You can create a copy-only backup with SQL Server Management Studio, Transact-SQL, or PowerShell.

<a id="SSMSProcedure"></a>

### A. Use SQL Server Management Studio

In this example, a copy-only backup of the `Sales` database is backed up to disk at the default backup location.

1. In **Object Explorer**, connect to an instance of the SQL Server Database Engine and then expand that instance.

1. Expand **Databases**, right-click `Sales`, point to **Tasks**, and then select **Back Up...**.

1. On the **General** page in the **Source** section, check the **Copy-only backup** checkbox.

1. Select **OK**.

<a id="TsqlProcedure"></a>

### B. Use Transact-SQL

This example creates a copy-only backup for the `Sales` database utilizing the `COPY_ONLY` parameter. A copy-only backup of the transaction log is taken as well.

```sql
BACKUP DATABASE Sales
TO DISK = 'E:\BAK\Sales_Copy.bak'
WITH COPY_ONLY;

BACKUP LOG Sales
TO DISK = 'E:\BAK\Sales_LogCopy.trn'
WITH COPY_ONLY;
```

> **Note**
> `COPY_ONLY` has no effect when specified with the `DIFFERENTIAL` option.

<a id="TsqlProcedureManagedInstance"></a>

### C. Use Transact-SQL and Azure SQL Managed Instance

Azure SQL Managed Instance supports taking `COPY_ONLY` full backups. The example performs a `COPY_ONLY` backup of `MyDatabase` to the Microsoft Azure Blob Storage. The storage Account name is `mystorageaccount`. The container is called `myfirstcontainer`. A storage access policy is created with read, write, delete, and list rights. The SQL Server credential, `https://mystorageaccount.blob.core.windows.net/myfirstcontainer`, was created using a Shared Access Signature that is associated with the Storage Access Policy secret. For information on SQL Server backup to the Microsoft Azure Blob Storage, see [SQL Server backup and restore with Azure Blob Storage](<sql_server_backup_and_restore_with_microsoft.md>) and [SQL Server backup to URL for Microsoft Azure Blob Storage](<sql_server_backup_to_url/_index.md>).

```sql
-- Prerequisite to have write permissions
CREATE CREDENTIAL [https://mystorageaccount.blob.core.windows.net/myfirstcontainer]
WITH IDENTITY = 'SHARED ACCESS SIGNATURE',
SECRET = 'sp=...'; -- Enter your secret SAS token here.

BACKUP DATABASE MyDatabase
TO URL = 'https://mystorageaccount.blob.core.windows.net/myfirstcontainer/MyDatabaseBackup.bak'
WITH STATS = 5, COPY_ONLY;
```

To take a copy-only backup divided into multiple stripes, use this example:

```sql
BACKUP DATABASE MyDatabase
TO URL = 'https://mystorageaccount.blob.core.windows.net/myfirstcontainer/MyDatabase-01.bak',
URL = 'https://mystorageaccount.blob.core.windows.net/myfirstcontainer/MyDatabase-02.bak',
URL = 'https://mystorageaccount.blob.core.windows.net/myfirstcontainer/MyDatabase-03.bak',
URL = 'https://mystorageaccount.blob.core.windows.net/myfirstcontainer/MyDatabase-04.bak'
WITH COPY_ONLY;
```

<a id="PowerShellProcedure"></a>

### D. Use PowerShell

This example creates a copy-only backup for the `Sales` database utilizing the `-CopyOnly` parameter.

```powershell
Backup-SqlDatabase -ServerInstance 'SalesServer' -Database 'Sales' -BackupFile 'E:\BAK\Sales_Copy.bak' -CopyOnly
```

## Related tasks

### Create a full or log backup

- [Create a Full Database Backup](<create_a_full_database_backup_sql_server/_index.md>)
- [Back up a transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-a-transaction-log-sql-server)

### View copy-only backups

- [backupset (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/backupset-transact-sql)

### Set up and use the SQL Server PowerShell provider

- [SQL Server PowerShell Provider](https://learn.microsoft.com/en-us/powershell/sql-server/sql-server-powershell-provider)

## Related content

- [Backup overview (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-overview-sql-server)
- [Recovery models (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/recovery-models-sql-server)
- [Copy Databases with Backup and Restore](https://learn.microsoft.com/en-us/sql/relational-databases/databases/copy-databases-with-backup-and-restore)
- [Restore and recovery overview (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-and-recovery-overview-sql-server)
- [BACKUP (Transact-SQL)](<backup_transact_sql/_index.md>)
- [Backup-SqlDatabase](https://learn.microsoft.com/en-us/powershell/module/sqlserver/backup-sqldatabase)
