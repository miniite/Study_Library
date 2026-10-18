---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/restore_a_database_backup_using_ssms/02_Examples_A_Restore_a_full_database"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Restore a Database Backup Using SSMS - Examples - A. Restore a full database backup

[← Limitations and restrictions](<01_Limitations_and_restrictions.md>) · [Examples - B. Restore an earlier disk backup over an existing database →](<03_Examples_B_Restore_an_earlier_disk.md>) · section 2/9 of [Restore a Database Backup Using SSMS](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - This article explains how to restore a full SQL Server database backup using SQL Server Management Studio.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-a-database-backup-using-ssms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. In **Object Explorer**, connect to an instance of the SQL Server Database Engine and then expand that instance.  
1. Right-click **Databases** and select **Restore Database...**
1. On the **General** page, use the **Source** section to specify the source and location of the backup sets to restore. Select one of the following options:

    - **Database**

         Select the database to restore from the dropdown list. The list contains only databases that have been backed up according to the **msdb** backup history.

        > **Note**
        > If the backup is taken from a different server, the destination server will not have the backup history information for the specified database. In this case, select **Device** to manually specify the file or device to restore.

    - **Device**

         Select the browse (**...**) button to open the **Select backup devices** dialog box.

        - **Select backup devices** dialog box  

            **Backup media type**  
         Select a media type from the **Backup media type** dropdown list.  Note: The **Tape** option appears only if a tape drive is mounted on the computer, and the **Backup Device** option appears, only if at least one backup device exists.

            **Add**  
            Depending on the type of media you select from the **Backup media type** dropdown list, clicking **Add** opens one of the following dialog boxes. (If the list in the **Backup media** list box is full, the **Add** button is unavailable.)

            |Media type|Dialog box|Description|
            |----------------|----------------|-----------------|
            |**File**|**Locate Backup File**|In this dialog box, you can select a local file from the tree or specify a remote file using its fully qualified universal naming convention (UNC) name. For more information, see [Backup Devices &#40;SQL Server&#41;](<../backup_devices_sql_server/_index.md>).|
            |**Device**|**Select Backup Device**|In this dialog box, you can select from a list of the logical backup devices defined on the server instance.|
            |**Tape**|**Select Backup Tape**|In this dialog box, you can select from a list of the tape drives that are physically connected to the computer running the instance of SQL Server.|
            |**URL**|**Select a Backup File Location**|In this dialog box, you can select an existing SQL Server credential/Azure storage container, add a new Azure storage container with a shared access signature, or generate a shared access signature and SQL Server credential for an existing storage container.  See also, [Connect to a Microsoft Azure Subscription](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/connect-to-a-microsoft-azure-subscription)|  
            |**S3 URL**|**Select S3 backup file location**|In this dialog box, enter the virtual host URL, and the Secret Key ID and Access Key ID for the S3-compatible object storage. For more information, see [SQL Server backup and restore with S3-compatible object storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-and-restore-with-s3-compatible-object-storage).|  

             **Remove**
             Removes one or more selected files, tapes, or logical backup devices.

             **Contents**
            Displays the media contents of a selected file, tape, or logical backup device.  This button may not function if the media type is **URL**.  

             **Backup media**
             Lists the selected media.

             After you add the devices you want to the **Backup media** list box, select **OK** to return to the **General** page.

         In the **Source: Device: Database** list box, select the name of the database that should be restored.

         > **Note**
         > This list is only available when **Device** is selected. Only databases that have backups on the selected device will be available.

1. In the **Destination** section, the **Database** box is automatically populated with the name of the database to be restored. To change the name of the database, enter the new name in the **Database** box.
1. In the **Restore to** box, leave the default as **To the last backup taken** or select **Timeline** to access the **Backup Timeline** dialog box to manually select a point in time to stop the recovery action. For more information on selecting a specific point in time, see [Backup Timeline](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-timeline).
1. In the **Backup sets to restore** grid, select the backups to restore. This grid displays the backups available for the specified location. By default, a recovery plan is suggested. To override the suggested recovery plan, you can change the selections in the grid. Backups that depend on the restoration of an earlier backup are automatically deselected when the earlier backup is deselected. For information about the columns in the **Backup sets to restore** grid, see [Restore Database &#40;General Page&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-database-general-page).
1. Optionally, select **Files** in the **Select a page** pane to access the **Files** dialog box. From here, you can restore the database to a new location by specifying a new restore destination for each file in the **Restore the database files as** grid. For more information about this grid, see [Restore Database &#40;Files Page&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-database-files-page).
1. To view or select the advanced options, on the **Options** page, in the **Restore options** panel, you can select any of the following options, if appropriate for your situation:

   1. **WITH** options (not required):

      - **Overwrite the existing database (WITH REPLACE)**

      - **Preserve the replication settings (WITH KEEP_REPLICATION)**

      - **Restrict access to the restored database (WITH RESTRICTED_USER)**

   1. Select an option for the **Recovery state** box. This box determines the state of the database after the restore operation.

      - **RESTORE WITH RECOVERY** is the default behavior that leaves the database ready for use by rolling back the uncommitted transactions. No additional transaction logs can be restored. Select this option if you're restoring all of the necessary backups now.

      - **RESTORE WITH NORECOVERY** which leaves the database non-operational, and doesn't roll back the uncommitted transactions. Additional transaction logs can be restored. The database can't be used until it's recovered.

      - **RESTORE WITH STANDBY** which leaves the database in read-only mode. It undoes uncommitted transactions, but saves the undo actions in a standby file so that recovery effects can be reverted.

   1. **Take tail-log backup before restore.** Not all restore scenarios require a tail-log backup. For more information, see **Scenarios That Require a Tail-Log Backup** from [Tail-Log Backups (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/tail-log-backups-sql-server).
  
   1. Restore operations may fail if there are active connections to the database. Check the **Close existing connections option** to ensure that all active connections between Management Studio and the database are closed. This check box sets the database to single user mode before the restore operations, and sets the database to multi-user mode when complete.
  
   1. Select **Prompt before restoring each backup** if you wish to be prompted between each restore operation. This isn't necessary unless the database is large and you wish to monitor the status of the restore operation.

   For more information about these restore options, see [Restore Database &#40;Options Page&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-database-options-page).

1. Select **OK**.
