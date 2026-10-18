---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/07_6_Generate_activity_and_backup_log"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server - 6 - Generate activity and backup log using file-snapshot backup

[← 5 - Backup database using file-snapshot backup](<06_5_Backup_database_using_file_snaps.md>) · [7 - Restore a database to a point in time →](<08_7_Restore_a_database_to_a_point_in.md>) · section 7/11 of [Tutorial: Use Azure Blob Storage with SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you generate activity in the `AdventureWorks2025` database and periodically create transaction log backups using file-snapshot backups. For more information on using file snapshot backups, see [File-Snapshot Backups for Database Files in Azure](<../../Backup_and_Restore/file_snapshot_backups_for_database_files_in_a/_index.md>).

To generate activity in the `AdventureWorks2025` database and periodically create transaction log backups using file-snapshot backups, follow these steps:

1. Launch SSMS.

1. Open two new query windows and connect each to the SQL Server instance of the database engine in your Azure virtual machine.

1. Copy, paste, and execute the following Transact-SQL script into one of the query windows. The `Production.Location` table has 14 rows before we add new rows in step 4.

   ```sql
   -- Verify row count at start
   SELECT COUNT(*)
   FROM AdventureWorks2022.Production.Location;
   ```

1. Copy and paste the following two Transact-SQL scripts into the two separate query windows. Modify the URL appropriately for your storage account name and the container that you specified in section 1 and then execute these scripts simultaneously in separate query windows. These scripts take a few minutes to complete.

   ```sql
   -- Insert 30,000 new rows into the Production.Location table in the AdventureWorks2022 database in batches of 75
   DECLARE @count AS INT = 1, @inner AS INT;

   WHILE @count < 400
       BEGIN
           BEGIN TRANSACTION;
           SET @inner = 1;
           WHILE @inner <= 75
               BEGIN
                   INSERT INTO AdventureWorks2022.Production.Location (
                       Name,
                       CostRate,
                       Availability,
                       ModifiedDate
                   )
                   VALUES (NEWID(), .5, 5.2, GETDATE());
                   SET @inner = @inner + 1;
               END
           COMMIT TRANSACTION;
           WAITFOR DELAY '00:00:01';
           SET @count = @count + 1;
       END

   SELECT COUNT(*)
   FROM AdventureWorks2022.Production.Location;
   ```

   ```sql
   --take 7 transaction log backups with FILE_SNAPSHOT, one per minute, and include the row count and the execution time in the backup file name
   DECLARE @count INT=1, @device NVARCHAR(120), @numrows INT;
   WHILE @count <= 7
      BEGIN
            SET @numrows = (SELECT COUNT (*) FROM AdventureWorks2022.Production.Location);
            SET @device = 'https://<storage-account>.blob.core.windows.net/<container-name>/tutorial-' + CONVERT (varchar(10),@numrows) + '-' + FORMAT(GETDATE(), 'yyyyMMddHHmmss') + '.bak';
            BACKUP LOG AdventureWorks2022 TO URL = @device WITH FILE_SNAPSHOT;
            SELECT * from sys.fn_db_backup_file_snapshots ('AdventureWorks2022');
         WAITFOR DELAY '00:1:00';
            SET @count = @count + 1;
      END;
   ```

1. Review the output of the first script and notice that final row count is now 29,939.

   ![Screenshot from SSMS showing a result set with row count of 29,939.](<../../../_media/29_thousand_rows_23b2cd.png>)

1. Review the output of the second script and notice that each time the `BACKUP LOG` statement is executed that two new file snapshots are created, one file snapshot of the log file and one file snapshot of the data file - for a total of two file snapshots for each database file. After the second script completes, notice that there are now a total of 16 file snapshots, 8 for each database file - one from the `BACKUP DATABASE` statement and one for each execution of the `BACKUP LOG` statement.

   ![Screenshot from SSMS showing the result set of backup snapshot history.](<../../../_media/snapshot_back_results_fc3457.png>)

1. In Object Explorer, connect to Azure storage.

1. Expand **Containers**, expand the container that you created in section 1 and verify that seven new backup files appear, along with the data files from the previous sections (refresh the node as needed).

   ![Screenshot from Object Explorer in SSMS with multiple snapshots in Azure Container.](<../../../_media/tutorial_snapshots_in_container_b75bac.png>)
