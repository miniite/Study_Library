---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_a_database_backup_using_ssms/05_Examples_D_Restore_to_a_point_in_t"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Restore a Database Backup Using SSMS - Examples - D.  Restore to a point in time

[← Examples - C.  Restore an earlier disk backup with a new database name where the original database still exists](<04_Examples_C_Restore_an_earlier_disk.md>) · [Examples - E.  Restore a backup from the Microsoft Azure storage service →](<06_Examples_E_Restore_a_backup_from_t.md>) · section 5/9 of [Restore a Database Backup Using SSMS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - This article explains how to restore a full SQL Server database backup using SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example restores a database to its state as of `1:23:17 PM` on `May 30, 2016` and shows a restore operation that involves multiple log backups. The database doesn't currently exist on the server.

1. In **Object Explorer**, connect to an instance of the SQL Server Database Engine and then expand that instance.  
1. Right-click **Databases** and select **Restore Database...**  
1. On the **General** page, select **Device** under the **Source** section.
1. Select the browse (**...**) button to open the **Select backup devices** dialog box. Select **Add** and navigate to your full backup and all relevant transaction log backups.  Select **OK** after you have selected your disk backup files.
1. Select **OK** to return to the **General** page.
1. In the **Destination** section, select **Timeline** to access the **Backup Timeline** dialog box to manually select a point in time to stop the recovery action.
1. Select **Specific date and time**.  
1. Change the **Timeline interval** to **Hour** in the dropdown list (optional).  
1. Move the slider to the desired time.
1. Select **OK** to return to the General page.
1. Select **OK**.
