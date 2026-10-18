---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_a_database_backup_using_ssms/04_Examples_C_Restore_an_earlier_disk"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Restore a Database Backup Using SSMS - Examples - C.  Restore an earlier disk backup with a new database name where the original database still exists

[← Examples - B. Restore an earlier disk backup over an existing database](<03_Examples_B_Restore_an_earlier_disk.md>) · [Examples - D.  Restore to a point in time →](<05_Examples_D_Restore_to_a_point_in_t.md>) · section 4/9 of [Restore a Database Backup Using SSMS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - This article explains how to restore a full SQL Server database backup using SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example restores an earlier disk backup of `Sales` and creates a new database called `SalesTest`.  The original database, `Sales`, still exists on the server.

1. In **Object Explorer**, connect to an instance of the SQL Server Database Engine and then expand that instance.  
1. Right-click **Databases** and select **Restore Database...**  
1. On the **General** page, select **Device** under the **Source** section.
1. Select the browse (**...**) button to open the **Select backup devices** dialog box. Select **Add** and navigate to your backup. Select **OK** after you've selected your disk backup file(s).
1. Select **OK** to return to the **General** page.
1. In the **Destination** section, the **Database** box is automatically populated with the name of the database to be restored. To change the name of the database, enter the new name in the **Database** box.
1. Select **Options** in the **Select a page** pane.
1. Under the **Tail-log backup** section, uncheck "**Take tail-log backup before restore**".

    > **Important**
    > Not unchecking this option will result in the existing database, `Sales`, to change to the restoring state.

1. Select **OK**.

    > **Note**
    > If you receive the following error message:
    > "System.Data.SqlClient.SqlError: The tail of the log for the database "`Sales`" has not been backed up. Use `BACKUP LOG WITH NORECOVERY` to backup the log if it contains work you do not want to lose. Use the `WITH REPLACE` or `WITH STOPAT` clause of the `RESTORE` statement to just overwrite the contents of the log. (Microsoft.SqlServer.SmoExtended)".
    > Then you likely did not enter the new database name from Step 6, above. Restore normally prevents accidentally overwriting a database with a different database. If the database specified in a `RESTORE` statement already exists on the current server and the specified database family GUID differs from the database family GUID recorded in the backup set, the database is not restored. This is an important safeguard.
