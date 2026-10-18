---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/10_9_Manage_backup_sets_and_file_snap"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server - 9 - Manage backup sets and file-snapshot backups

[← 8 - Restore as new database from log backup](<09_8_Restore_as_new_database_from_log.md>) · [Related content →](<11_Related_content.md>) · section 10/11 of [Tutorial: Use Azure Blob Storage with SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you delete a backup set using the [sp_delete_backup](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/snapshot-backup-sp-delete-backup) system stored procedure. This system stored procedure deletes the backup file and the file snapshot on each database file associated with this backup set.

> **Note**
> If you attempt to delete a backup set by deleting the backup file from the Azure Blob Storage container, you only delete the backup file itself - the associated file snapshots remain. If you find yourself in this scenario, use the [sys.fn_db_backup_file_snapshots](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_db_backup_file_snapshots_transact_sql.md>) system function to identify the URL of the orphaned file snapshots and use the [sp_delete_backup_file_snapshot](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/snapshot_backup_sp_delete_backup_file_snapsho.md>) system stored procedure to delete each orphaned file snapshot. For more information, see [File-Snapshot Backups for Database Files in Azure](<../../Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/_index.md>).

To delete a file-snapshot backup set, follow these steps:

1. Launch SSMS.

1. Open a new query window and connect to the SQL Server instance of the database engine in your Azure virtual machine (or to any SQL Server instance with permissions to read and write on this container).

1. Copy and paste the following Transact-SQL script into the query window. Select the log backup you wish to delete along with its associated file snapshots. Modify the URL appropriately for your storage account name and the container that you specified in section 1, provide the log backup file name and then execute this script.

   ```sql
   EXECUTE sys.sp_delete_backup 'https://<storage-account>.blob.core.windows.net/<container-name>/tutorial-21764-20181003205236.bak';
   ```

1. In Object Explorer, connect to Azure storage.

1. Expand **Containers**, expand the container that you created in section 1 and verify that the backup file you used in step 3 no longer appears in this container (refresh the node as necessary).

   ![Screenshot of SQL Server Management Studios storage browser showing Azure containers and the deletion of the transaction log backup blob.](<../../../_media/deleted_backup_snapshot_367190.png>)

1. Copy, paste, and execute the following Transact-SQL script into the query window to verify that two file snapshots have been deleted.

   ```sql
   -- verify that two file snapshots have been removed
   SELECT *
   FROM sys.fn_db_backup_file_snapshots('AdventureWorks2022');
   ```

   ![Screenshot of the SSMS results pane showing two file snapshots deleted.](<../../../_media/results_of_two_deleted_snapshot_files_1b12a4.png>)

## 10 - Remove resources

Once you're done with this tutorial, and to conserve resources, be sure to delete the resource group created in this tutorial.

To delete the resource group, run the following PowerShell code:

  ```powershell
  # Define global variables for the script
  $prefixName = '<prefix name>' # should be the same as the beginning of the tutorial

  # Set a variable for the name of the resource group you will create or use
  $resourceGroupName = $prefixName + 'rg'

  # Adds an authenticated Azure account for use in the session
  Connect-AzAccount

  # Set the tenant, subscription and environment for use in the rest of
  Set-AzContext -SubscriptionId $subscriptionID

  # Remove the resource group
  Remove-AzResourceGroup -Name $resourceGroupName
  ```
