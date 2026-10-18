---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_a_database_backup_using_ssms/01_Limitations_and_restrictions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Restore a Database Backup Using SSMS - Limitations and restrictions

[← overview](<_index.md>) · [Examples - A. Restore a full database backup →](<02_Examples_A_Restore_a_full_database.md>) · section 1/9 of [Restore a Database Backup Using SSMS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - This article explains how to restore a full SQL Server database backup using SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you can restore a database under the full or bulk-logged recovery model, you may need to back up the active transaction log (known as [tail of the log](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/tail-log-backups-sql-server). For more information, see [Back Up a Transaction Log &#40;SQL Server&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-a-transaction-log-sql-server).  

When restoring a database from another instance, consider the information from [Manage Metadata When Making a Database Available on Another Server Instance (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/databases/manage-metadata-when-making-a-database-available-on-another-server).

To restore an encrypted database, you need access to the certificate or asymmetric key used to encrypt that database. Without the certificate or asymmetric key, you can't restore that database. Save the certificate used to encrypt the database encryption key for as long as you need to save the backup. For more information, see [SQL Server Certificates and Asymmetric Keys](https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-server-certificates-and-asymmetric-keys).

If you restore an older version database to a newer version of SQL Server, that database will automatically upgrade to the new version. This prevents the database from being used with an older version of the Database Engine. However, this relates to metadata upgrade and doesn't affect the [database compatibility level](https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-compatibility-level-of-a-database). If the compatibility level of a user database is 100 or higher before upgrade, it remains the same after upgrade. If the compatibility level is 90 before upgrade, in the upgraded database, the compatibility level is set to 100, which is the lowest supported compatibility level in SQL Server 2016 (13.x) and greater. For more information, see [ALTER DATABASE Compatibility Level &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-compatibility-level).  
  
Typically, the database becomes available immediately. However, if a SQL Server 2005 (9.x) database has full-text indexes, the upgrade process either imports, resets, or rebuilds the indexes, depending on the setting of the **Full-Text Upgrade Option** server property. If you set upgrade option to **Import** or **Rebuild**, the full-text indexes will be unavailable during the upgrade. Depending on the amount of data being indexed, importing can take several hours; rebuilding will take up to 10 times longer.

When you set upgrade option to **Import**, if a full-text catalog isn't available, the associated full-text indexes are rebuilt. For information about viewing or changing the setting of the **Full-Text Upgrade Option** property, see [Manage and Monitor Full-Text Search for a Server Instance](https://learn.microsoft.com/en-us/sql/relational-databases/search/manage-and-monitor-full-text-search-for-a-server-instance).

For information on SQL Server restore from Azure Blob Storage, see [SQL Server Backup and Restore with Microsoft Azure Blob Storage](<../sql_server_backup_and_restore_with_microsoft.md>).
