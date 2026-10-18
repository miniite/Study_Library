---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/tutorial_sql_server_backup_and_restore_to_azu/05_Back_up_database"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: SQL backup and restore to Azure Blob Storage - Back up database

[← Create credential](<04_Create_credential.md>) · [Delete database →](<06_Delete_database.md>) · section 5/7 of [Quickstart: SQL backup and restore to Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Quickstart: learn how to write backups to and restore from the Azure Blob Storage. Create an Azure Blob Storage container, write a backup, and then restore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, back up the database `SQLTestDB` to your Azure Blob storage account using either the GUI within SQL Server Management Studio, or Transact-SQL (T-SQL). 

**SSMS**

1. If the **Back Up Database** wizard is not already open, expand the **Databases** node within **Object Explorer** of [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms).
1. Right-click your new `SQLTestDB` database, hover over **Tasks** and then select **Back up...** to launch the **Back Up Database** wizard. 
1. Select **URL** from the **Back up to** dropdown list, and then select **Add** to launch the **Select Backup Destination** dialog box. 

   ![Back up to URL](<../../../_media/back_up_to_url_60a660.png>)

1. Select the container you created in the previous step in the **Azure storage container** dropdown list. 

   ![Azure storage container](<../../../_media/azure_storage_container_100d6f.png>)

1. Select **OK** on the **Back Up Database** wizard to back up your database. 
1. Select **OK** once your database is backed up successfully to close all backup-related windows. 

   > **Tip**
   > You can script out the Transact-SQL behind this command by selecting **Script** at the top of the **Back Up Database** wizard: 
   > ![Script command](<../../../_media/script_backup_command_e39ff6.png>)

**Transact-SQL**

Back up your database using Transact-SQL by running the following command: 

```sql
USE [master]

BACKUP DATABASE [SQLTestDB] 
TO  URL = N'https://msftutorialstorage.blob.core.windows.net/sql-backup/sqltestdb_backup_2020_01_01_000001.bak' 
WITH  COPY_ONLY, CHECKSUM
GO
```

---
