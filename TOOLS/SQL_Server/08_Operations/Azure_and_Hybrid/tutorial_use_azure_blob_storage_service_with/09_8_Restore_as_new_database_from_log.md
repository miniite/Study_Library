---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/09_8_Restore_as_new_database_from_log"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server - 8 - Restore as new database from log backup

[← 7 - Restore a database to a point in time](<08_7_Restore_a_database_to_a_point_in.md>) · [9 - Manage backup sets and file-snapshot backups →](<10_9_Manage_backup_sets_and_file_snap.md>) · section 9/11 of [Tutorial: Use Azure Blob Storage with SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you restore the `AdventureWorks2025` database as a new database from a file-snapshot transaction log backup.

In this scenario, you're performing a restore to a SQL Server instance on a different virtual machine for the purposes of business analysis and reporting. Restoring to a different instance on a different virtual machine offloads the workload to a virtual machine dedicated and sized for this purpose, removing its resource requirements from the transactional system.

Restore from a transaction log backup with file-snapshot backup is quick, substantially quicker than with traditional streaming backups. With traditional streaming backups, you need to use the full database backup, perhaps a differential backup, and some or all of the transaction log backups (or a new full database backup). However, with file-snapshot log backups, you only need the most recent log backup (or any other log backup or any two adjacent log backups for point in time restore to a point between two log backup times). To be clear, you only need one log file-snapshot backup set because each file-snapshot log backup creates a file snapshot of each database file (each data file and the log file).

To restore a database to a new database from a transaction log backup using file snapshot backup, follow these steps:

1. Launch SSMS.

1. Open a new query window and connect to the SQL Server instance of the database engine in an Azure virtual machine.

   If this is a different Azure virtual machine than you have been using for the previous sections, make sure you have followed the steps in [2 - Create a SQL Server credential using a shared access signature](#2---create-a-sql-server-credential-using-a-shared-access-signature). If you wish to restore to a different container, follow the steps in [1 - Create stored access policy and shared access storage](#1---create-stored-access-policy-and-shared-access-storage) for the new container.

1. Copy and paste the following Transact-SQL script into the query window. Select the log backup file you wish to use. Modify the URL appropriately for your storage account name and the container that you specified in section 1, provide the log backup file name and then execute this script.

   ```sql
   -- restore as a new database from a transaction log backup file
   RESTORE DATABASE AdventureWorks2022_EOM
       FROM URL = 'https://<storage-account>.blob.core.windows.net/<container-name>/<logbackupfile.bak>'
   WITH MOVE 'AdventureWorks2022_data' TO 'https://<storage-account>.blob.core.windows.net/<container-name>/AdventureWorks2022_EOM_Data.mdf',
        MOVE 'AdventureWorks2022_log' TO 'https://<storage-account>.blob.core.windows.net/<container-name>/AdventureWorks2022_EOM_Log.ldf',
        RECOVERY;
        --, REPLACE
   ```

1. Review the output to verify the restore was successful.

1. In Object Explorer, connect to Azure storage.

1. Expand **Containers**, expand the container that you created in section 1 (refresh if necessary) and verify that the new data and log files appear in the container, along with the blobs from the previous sections.

   ![Screenshot of SQL Server Management Studio's storage browser of Azure containers showing the data and log files for the new database.](<../../../_media/new_db_in_azure_container_52019a.png>)
