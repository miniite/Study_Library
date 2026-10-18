---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/06_5_Backup_database_using_file_snaps"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server - 5 - Backup database using file-snapshot backup

[← 4 - Restore database to virtual machine from URL](<05_4_Restore_database_to_virtual_mach.md>) · [6 - Generate activity and backup log using file-snapshot backup →](<07_6_Generate_activity_and_backup_log.md>) · section 6/11 of [Tutorial: Use Azure Blob Storage with SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you back up the `AdventureWorks2025` database in your Azure virtual machine using file-snapshot backup to perform a nearly instantaneous backup using Azure snapshots. For more information on file-snapshot backups, see [File-Snapshot Backups for Database Files in Azure](<../../Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/_index.md>)

To back up the `AdventureWorks2025` database using file-snapshot backup, follow these steps:

1. Launch SSMS.

1. Open a new query window and connect to the SQL Server instance of the database engine in your Azure virtual machine.

1. Copy, paste, and execute the following Transact-SQL script into the query window (don't close this query window - you execute this script again in step 5). This system stored procedure enables you to view the existing file snapshot backups for each file that comprises a specified database. You can see that there are no file snapshot backups for this database.

   ```sql
   -- Verify that no file snapshot backups exist
   SELECT *
   FROM sys.fn_db_backup_file_snapshots('AdventureWorks2022');
   ```

1. Copy and paste the following Transact-SQL script into the query window. Modify the URL appropriately for your storage account name and the container that you specified in section 1 and then execute this script. Notice how quickly this backup occurs.

   ```sql
   -- Backup the AdventureWorks2022 database with FILE_SNAPSHOT
   BACKUP DATABASE AdventureWorks2022
      TO URL = 'https://<storage-account>.blob.core.windows.net/<container-name>/AdventureWorks2022_Azure.bak'
      WITH FILE_SNAPSHOT;
   ```

1. After verifying that the script in step 4 executed successfully, execute the following script again. The file-snapshot backup operation in step 4 generated file-snapshots of both the data and log file.

   ```sql
   -- Verify that two file-snapshot backups exist
   SELECT *
   FROM sys.fn_db_backup_file_snapshots('AdventureWorks2022');
   ```

   ![Screenshot from SSMS of the results of fn_db_backup_file_snapshots, showing snapshots.](<../../../_media/results_showing_snapshot_b8db92.png>)

1. In Object Explorer, in your SQL Server instance in your Azure virtual machine, expand the **Databases** node and verify that the `AdventureWorks2025` database has been restored to this instance (refresh the node as necessary).

1. In Object Explorer, connect to Azure storage.

1. Expand **Containers**, expand the container that you created in section 1 and verify that the `AdventureWorks2022_Azure.bak` from step 4 earlier appears in this container, along with the backup file from section 3 and the database files from section 4 (refresh the node as necessary).

   ![Screenshot from Object Explorer in SSMS showing the snapshot backup on Azure.](<../../../_media/snapshot_backup_on_azure_f1b707.png>)
