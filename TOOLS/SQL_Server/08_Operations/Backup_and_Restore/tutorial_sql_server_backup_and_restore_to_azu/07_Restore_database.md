---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/tutorial_sql_server_backup_and_restore_to_azu/07_Restore_database"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: SQL backup and restore to Azure Blob Storage - Restore database

[← Delete database](<06_Delete_database.md>) · [overview ↑](<_index.md>) · section 7/7 of [Quickstart: SQL backup and restore to Azure Blob Storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Quickstart: learn how to write backups to and restore from the Azure Blob Storage. Create an Azure Blob Storage container, write a backup, and then restore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service](https://learn.microsoft.com/en-us/sql/relational-databases/tutorial-sql-server-backup-and-restore-to-azure-blob-storage-service); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, restore the database using either the GUI in SQL Server Management Studio, or with Transact-SQL. 

**SSMS**

1. Right-click the **Databases** node in **Object Explorer** within SQL Server Management Studio and select **Restore Database**. 
1. Select **Device** and then select the ellipses (...) to choose the device. 

   ![Select restore device](<../../../_media/select_restore_device_967790.png>)

1. Select **URL** from the **Backup media type** dropdown list and select **Add** to add your device. 

   ![Add backup device](<../../../_media/add_backup_device_2182dc.png>)

1. Select the container from the dropdown list and then paste in the Shared Access Signature (SAS) you saved when creating the credential. 

   ![Screenshot of the Select a Backup File Location dialog box with the Shared Access Signature field populated.](<../../../_media/restore_from_container_8003fb.png>)

1. Select **OK** to select the backup file location. 
1. Expand **Containers** and select the container where your backup file exists. 
1. Select the backup file you want to restore and then select **OK**. If no files are visible, then you may be using the wrong SAS key. You can regenerate the SAS key again by following the same steps as before to add the container. 

   ![Select restore file](<../../../_media/select_restore_file_81af99.png>)

1. Select **OK** to close the **Select backup devices** dialog box.
1. Select **OK** to restore your database.

**Transact-SQL**

To restore your on-premises database from Azure Blob storage, modify the following Transact-SQL command to use your own storage account and then run it within a new query window.

```sql
USE [master]
RESTORE DATABASE [SQLTestDB] FROM 
URL = N'https://msftutorialstorage.blob.core.windows.net/sql-backup/sqltestdb_backup_2020_01_01_000001.bak'
```

---

## Related content

- [SQL Server backup and restore with Azure Blob Storage](<../sql_server_backup_and_restore_with_microsoft.md>)
- [SQL Server backup to URL for Microsoft Azure Blob Storage best practices and troubleshooting](<../sql_server_backup_to_url_best_practices_and_t/_index.md>)
