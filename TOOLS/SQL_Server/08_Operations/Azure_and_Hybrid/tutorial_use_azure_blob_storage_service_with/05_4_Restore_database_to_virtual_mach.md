---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/05_4_Restore_database_to_virtual_mach"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server - 4 - Restore database to virtual machine from URL

[← 3 - Database BACKUP to URL](<04_3_Database_BACKUP_to_URL.md>) · [5 - Backup database using file-snapshot backup →](<06_5_Backup_database_using_file_snaps.md>) · section 5/11 of [Tutorial: Use Azure Blob Storage with SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you restore the `AdventureWorks2025` database to your SQL Server instance in your Azure virtual machine.

> **Note**
> For the purposes of simplicity in this tutorial, we use the same container for the data and log files that we used for the database backup. In a production environment, you would likely use multiple containers, and frequently multiple data files as well. You could also consider striping your backup across multiple blobs to increase backup performance when backing up a large database.

To restore the `AdventureWorks2025` database from Azure Blob Storage to your SQL Server instance in your Azure virtual machine, follow these steps:

1. Launch SSMS.

1. Open a new query window and connect to the SQL Server instance of the database engine in your Azure virtual machine.

1. Copy and paste the following Transact-SQL script into the query window. Modify the URL appropriately for your storage account name and the container that you specified in section 1 and then execute this script.

   ```sql
   -- Restore AdventureWorks2022 from URL to SQL Server instance using Azure Blob Storage for database files
   RESTORE DATABASE AdventureWorks2022
       FROM URL = 'https://<storage-account>.blob.core.windows.net/<container-name>/AdventureWorks2022_onprem.bak'
   WITH MOVE 'AdventureWorks2022_data' TO 'https://<storage-account>.blob.core.windows.net/<container-name>/AdventureWorks2022_Data.mdf',
        MOVE 'AdventureWorks2022_log' TO 'https://<storage-account>.blob.core.windows.net/<container-name>/AdventureWorks2022_Log.ldf';
        --, REPLACE
   ```

1. Open Object Explorer and connect to your Azure SQL Server instance.

1. In Object Explorer, expand the **Databases** node and verify that the `AdventureWorks2025` database has been restored (refresh the node as necessary).

   1. Right-click **AdventureWorks2025**, and select **Properties**.

   1. Select **Files** and verify that the paths for the two database files are URLs pointing to blobs in your Azure Blob Storage container (select **Cancel** when done).

   ![Screenshot of SSMS of the AdventureWorks2022 database on the Azure VM.](<../../../_media/adventureworks_on_azure_vm_9a8a84.png>)

1. In Object Explorer, connect to Azure storage.

   1. Expand **Containers**, expand the container that you created in section 1 and verify that the `AdventureWorks2022_Data.mdf` and `AdventureWorks2022_Log.ldf` from step 3 earlier appears in this container, along with the backup file from section 3 (refresh the node as necessary).

   ![Screenshot from Object Explorer in SSMS showing the data files within container, on Azure beneath a SQL Server instance entry.](<../../../_media/data_files_in_container_e02c55.png>)
