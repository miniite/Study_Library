---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restoring_from_backups_stored_in_microsoft_az"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restoring-from-backups-stored-in-microsoft-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Restoring From Backups Stored in Microsoft Azure

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restoring-from-backups-stored-in-microsoft-azure)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand considerations for restoring a SQL Server database using a backup stored in Azure Blob storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restoring-from-backups-stored-in-microsoft-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restoring-from-backups-stored-in-microsoft-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  This topic outlines the considerations when restoring a database using a backup stored in Azure Blob Storage. This applies to backups created either by using SQL Server Backup to URL backup or by SQL Server managed backup to Microsoft Azure.  
  
 We recommend reviewing this topic if you have backups stored in Azure Blob Storage that you plan to restore, and then review the topics that describe the steps on how to restore a database which is the same for both on-premises and Azure backups.  
  
## Overview  
 The tools and methods that are used to restore a database from an on-premises backup apply to restoring a database from a cloud backup.  The following sections describe these considerations and any differences you should know about when you use backups stored in Azure Blob Storage.  
  
### Using Transact-SQL  
  
-   Since SQL Server must connect to an external source to retrieve the backup files, SQL Credential is used to authenticate to the storage account. Consequently, the RESTORE statement requires WITH CREDENTIAL option. For more information, see [SQL Server Backup and Restore with Microsoft Azure Blob Storage](<sql_server_backup_and_restore_with_microsoft.md>).  
  
-   If you are using the SQL Server managed backup to Microsoft Azure to manage your backups to the cloud, you can review all the available backups in the storage, by using the **smart_admin.fn_available_backups** system function. This system function returns all the available backups for a database in a table. As the results are returned in a table, you can filter or sort the results. For more information, see [managed_backup.fn_available_backups &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/managed-backup-fn-available-backups-transact-sql).  
  
### Using SQL Server Management Studio  
  
-   The restore task is used to restore a database using the SQL Server Management Studio. The backup media page now includes the **URL** option to show backup files stored in Azure Blob Storage. You also must provide the SQL Credential that is used to authenticate to the storage account. The **Backup sets to restore** grid is then populated with the available backups in the Azure Blob storage. For more information, see [Restoring from Azure storage Using SQL Server Management Studio](<sql_server_backup_to_url/_index.md>).  
  
### Optimizing Restores  

 To reduce restore write time, Add **perform volume maintenance tasks** user right to the SQL Server user account. For more information, see [Database File Initialization](https://learn.microsoft.com/en-us/sql/relational-databases/databases/database-instant-file-initialization). If restore is still slow with instant file initialization turned on, look at the size of the log file on the instance where the database was backed up. If the log is very large in size (multiple GBs), it would be expected that restore would be slow. During restore the log file must be zeroed which takes a significant amount of time. The initial restore of database transaction log files cannot benefit from instant file initialization.
  
 To reduce restore times it is recommended that you use compressed backups.  For backup sizes exceeding 25 GB, use [AzCopy utility](https://learn.microsoft.com/en-us/archive/blogs/windowsazurestorage/azcopy-uploadingdownloading-files-for-windows-azure-blobs) to download to the local drive and then perform the restore. For other backup best practices and recommendations, see [SQL Server Backup to URL Best Practices and Troubleshooting](<sql_server_backup_to_url_best_practices_and_t/_index.md>).  
  
In SQL Server 2016 (13.x) and later versions, block blob is preferred for Backup to URL. 

- If you're using page blobs, you can turn on [trace flag 3051](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql#tf3051) when doing the restore to generate a detailed log. This log file is placed in the log directory, and is named using the format: `BackupToUrl-\<instancename>-\<dbname>-action-\<PID>.log`. The log file includes information about each round trip to Azure Storage including timing that can be helpful in diagnosing the issue.  
  
### Topics on Performing Restore Operations  
  
-   [Complete Database Restores &#40;Simple Recovery Model&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/complete-database-restores-simple-recovery-model)  
  
-   [RESTORE &#40;Transact-SQL&#41;](<restore_statements_transact_sql/_index.md>)  
  
-   [Complete Database Restores &#40;Full Recovery Model&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/complete-database-restores-full-recovery-model)  
  
-   [File Restores &#40;Simple Recovery Model&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-restores-simple-recovery-model)  
  
-   [File Restores &#40;Full Recovery Model&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/file-restores-full-recovery-model)  
  
-   [Piecemeal Restores &#40;SQL Server&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/piecemeal-restores-sql-server)
