---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_a_database_backup_using_ssms/06_Examples_E_Restore_a_backup_from_t"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Restore a Database Backup Using SSMS - Examples - E.  Restore a backup from the Microsoft Azure storage service

[← Examples - D.  Restore to a point in time](<05_Examples_D_Restore_to_a_point_in_t.md>) · [Examples - F. Restore local backup to Microsoft Azure storage (URL) →](<07_Examples_F_Restore_local_backup_to.md>) · section 6/9 of [Restore a Database Backup Using SSMS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - This article explains how to restore a full SQL Server database backup using SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### Common Steps

The two examples below perform a restore of `Sales` from a backup located in the Microsoft Azure storage service.  The storage Account name is `mystorageaccount`.  The container is called `myfirstcontainer`.  For brevity, the first six steps are listed here once and all examples will start on **Step 7**.

1. In **Object Explorer**, connect to an instance of the SQL Server Database Engine and then expand that instance.
1. Right-click **Databases** and select **Restore Database...**.
1. On the **General** page, select **Device** under the **Source** section.
1. Select the browse (...) button to open the **Select backup devices** dialog box.
1. Select **URL** from the **Backup media type:** dropdown list.
1. Select **Add** and the **Select a Backup File Location** dialog box opens.

#### E1.   Restore a striped backup over an existing database and a shared access signature exists

A stored access policy has been created with read, write, delete, and list rights.  A shared access signature that is associated with the stored access policy was created for the container `https://mystorageaccount.blob.core.windows.net/myfirstcontainer`.  The steps are mostly the same if a SQL Server credential already exists.  The database `Sales` currently exists on the server.  The backup files are `Sales_stripe1of2_20160601.bak` and `Sales_stripe2of2_20160601.bak`.  

1. Select `https://mystorageaccount.blob.core.windows.net/myfirstcontainer` from the **Azure storage container:** dropdown list if the SQL Server credential already exists, else manually enter the name of the container, `https://mystorageaccount.blob.core.windows.net/myfirstcontainer`.
1. Enter the shared access signature in the **Shared Access Signature:** rich-text box.
1. Select **OK** and the **Locate Backup File in Microsoft Azure** dialog box opens.
1. Expand **Containers** and navigate to `https://mystorageaccount.blob.core.windows.net/myfirstcontainer`.
1. Hold ctrl and select files `Sales_stripe1of2_20160601.bak` and `Sales_stripe2of2_20160601.bak`.
1. Select **OK**.
1. Select **OK** to return to the **General** page.
1. Select **Options** in the **Select a page** pane.
1. Under the **Restore** options section, check **Overwrite the existing database (WITH REPLACE)**.
1. Under the **Tail-log backup** section, uncheck **Take tail-log backup before restore**.
1. Under the **Server connections** section, check **Close existing connections to destination database**.
1. Select **OK**.

#### E2. A shared access signature doesn't exist

In this example, the `Sales` database doesn't currently exist on the server.

1. Select **Add** and the **Connect to a Microsoft Subscription** dialog box will open.  
1. Complete the **Connect to a Microsoft Subscription** dialog box and then select **OK** to return the **Select a Backup File Location** dialog box.  See [Connect to a Microsoft Azure Subscription](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/connect-to-a-microsoft-azure-subscription) for additional information.
1. Select **OK** in the **Select a Backup File Location** dialog box and the **Locate Backup File in Microsoft Azure** dialog box opens.
1. Expand **Containers** and navigate to `https://mystorageaccount.blob.core.windows.net/myfirstcontainer`.
1. Select the backup file and then select **OK**.
1. Select **OK** to return to the **General** page.
1. Select **OK**.
