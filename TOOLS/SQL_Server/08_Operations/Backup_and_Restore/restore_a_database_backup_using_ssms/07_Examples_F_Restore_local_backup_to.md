---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_a_database_backup_using_ssms/07_Examples_F_Restore_local_backup_to"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Restore a Database Backup Using SSMS - Examples - F. Restore local backup to Microsoft Azure storage (URL)

[← Examples - E.  Restore a backup from the Microsoft Azure storage service](<06_Examples_E_Restore_a_backup_from_t.md>) · [Examples - G. Restore local backup from S3-compatible object storage (S3 URL) →](<08_Examples_G_Restore_local_backup_fr.md>) · section 7/9 of [Restore a Database Backup Using SSMS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - This article explains how to restore a full SQL Server database backup using SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `Sales` database will be restored to the Microsoft Azure storage container `https://mystorageaccount.blob.core.windows.net/myfirstcontainer` from a backup located at `E:\MSSQL\BAK`.  The SQL Server credential for the Azure container has already been created.  A SQL Server credential for the destination container must already exist as it can't be created through the **Restore** task.  The `Sales` database doesn't currently exist on the server.

1. In **Object Explorer**, connect to an instance of the SQL Server Database Engine and then expand that instance.
1. Right-click **Databases** and select **Restore Database...**.
1. On the **General** page, select **Device** under the **Source** section.
1. Select the browse (**...**) button to open the **Select backup devices** dialog box.  
1. Select **File** from the **Backup media type:** dropdown list.
1. Select **Add** and the **Locate Backup File** dialog box opens.
1. Navigate to `E:\MSSQL\BAK`, select the backup file and then select **OK**.
1. Select **OK** to return to the **General** page.
1. Select **Files** in the **Select a page** pane.
1. Check the box **Relocate all files to folder**.
1. Enter the container, `https://mystorageaccount.blob.core.windows.net/myfirstcontainer`, in the text boxes for **Data file folder:** and **Log file folder:**.
1. Select **OK**.
