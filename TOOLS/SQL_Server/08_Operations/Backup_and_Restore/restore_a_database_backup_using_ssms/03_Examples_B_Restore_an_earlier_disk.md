---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_a_database_backup_using_ssms/03_Examples_B_Restore_an_earlier_disk"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Restore a Database Backup Using SSMS - Examples - B. Restore an earlier disk backup over an existing database

[← Examples - A. Restore a full database backup](<02_Examples_A_Restore_a_full_database.md>) · [Examples - C.  Restore an earlier disk backup with a new database name where the original database still exists →](<04_Examples_C_Restore_an_earlier_disk.md>) · section 3/9 of [Restore a Database Backup Using SSMS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - This article explains how to restore a full SQL Server database backup using SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example restores an earlier disk backup of `Sales` and overwrites the existing `Sales` database.

1. In **Object Explorer**, connect to an instance of the SQL Server Database Engine and then expand that instance.  
1. Right-click **Databases** and select **Restore Database...**  
1. On the **General** page, select **Device** under the **Source** section.
1. Select the browse (**...**) button to open the **Select backup devices** dialog box. Select **Add** and navigate to your backup. Select **OK** after you've selected your disk backup file(s).
1. Select **OK** to return to the **General** page.
1. Select **Options** in the **Select a page** pane.
1. Under the **Restore options** section, check **Overwrite the existing database (WITH REPLACE)**.

    > **Note**
    > Not checking this option may result in the following error message: "System.Data.SqlClient.SqlError: The backup set holds a backup of a database other than the existing '`Sales`' database. (Microsoft.SqlServer.SmoExtended)"

1. Under the **Tail-log backup** section, uncheck **Take tail-log backup before restore**.

    > **Note**
    > Not all restore scenarios require a tail-log backup. You do not need a tail-log backup if the recovery point is contained in an earlier log backup. Also, a tail-log backup is unnecessary if you are moving or replacing (overwriting) a database and do not need to restore it to a point of time after its most recent backup. For more information, see [Tail-Log Backups (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/tail-log-backups-sql-server).

    This option isn't available for databases in the SIMPLE recovery model.

1. Under the **Server connections** section, check **Close existing connections to destination database**.

    > **Note**
    > Not checking this option may result in the following error message: "System.Data.SqlClient.SqlError: Exclusive access could not be obtained because the database is in use. (Microsoft.SqlServer.SmoExtended)"

1. Select **OK**.
