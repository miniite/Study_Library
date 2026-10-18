---
id: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid/tutorial_use_azure_blob_storage_service_with/08_7_Restore_a_database_to_a_point_in"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Azure_and_Hybrid"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Use Azure Blob Storage with SQL Server - 7 - Restore a database to a point in time

[← 6 - Generate activity and backup log using file-snapshot backup](<07_6_Generate_activity_and_backup_log.md>) · [8 - Restore as new database from log backup →](<09_8_Restore_as_new_database_from_log.md>) · section 8/11 of [Tutorial: Use Azure Blob Storage with SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Tutorial: Use Azure Blob Storage with SQL Server
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-use-azure-blob-storage-service-with-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this section, you restore the `AdventureWorks2025` database to a point in time between two of the transaction log backups.

With traditional backups, to accomplish point in time restore, you would need to use the full database backup, perhaps a differential backup, and all of the transaction log files up to and just past the point in time to which you wish to restore. With file-snapshot backups, you only need the two adjacent log backup files that provide the goal posts framing the time to which you wish to restore. You only need two log file snapshot backup sets because each log backup creates a file snapshot of each database file (each data file and the log file).

To restore a database to a specified point in time from file snapshot backup sets, follow these steps:

1. Launch SSMS.

1. Open a new query window and connect to the SQL Server instance of the database engine in your Azure virtual machine.

1. Copy, paste, and execute the following Transact-SQL script into the query window. Verify that the `Production.Location` table has 29,939 rows before we restore it to a point in time when there are fewer rows in step 4.

   ```sql
   -- Verify row count at start
   SELECT COUNT(*)
   FROM AdventureWorks2022.Production.Location;
   ```

   ![Screenshot of the SSMS results showing a row count of 29,939.](<../../../_media/29_thousand_rows_23b2cd.png>)

1. Copy and paste the following Transact-SQL script into the query window. Select two adjacent log backup files and convert the file name into the date and time you need for this script. Modify the URL appropriately for your storage account name and the container that you specified in section 1. Provide the first and second backup file names, provide the `STOPAT` time in the format of `June 26, 2018 01:48 PM`, and then execute this script. It takes a few minutes to complete.

   ```sql
   -- restore and recover to a point in time between the times of two transaction log backups, and then verify the row count
   ALTER DATABASE AdventureWorks2022
       SET SINGLE_USER
       WITH ROLLBACK IMMEDIATE;

   RESTORE DATABASE AdventureWorks2022 FROM URL = 'https://<storage-account>.blob.core.windows.net/<container-name>/<firstbackupfile>.bak'
       WITH NORECOVERY, REPLACE;

   RESTORE LOG AdventureWorks2022 FROM URL = 'https://<storage-account>.blob.core.windows.net/<container-name>/<secondbackupfile>.bak'
       WITH RECOVERY, STOPAT = 'June 26, 2018 01:48 PM';

   ALTER DATABASE AdventureWorks2022
       SET MULTI_USER;

   -- get new count
   SELECT COUNT(*)
   FROM AdventureWorks2022.Production.Location;
   ```

1. Review the output. After the restore the row count is 18,389, which is a row count number between log backup 5 and 6 (your row count can vary).

   ![Screenshot of 18,000 rows.](<../../../_media/18_thousand_rows_c23527.png>)
