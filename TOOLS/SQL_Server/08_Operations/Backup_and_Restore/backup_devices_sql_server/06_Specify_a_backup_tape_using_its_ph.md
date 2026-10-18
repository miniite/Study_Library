---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_devices_sql_server/06_Specify_a_backup_tape_using_its_ph"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Backup Devices (SQL Server) - Specify a backup tape using its physical name (Transact-SQL)

[← Using tape devices](<05_Using_tape_devices.md>) · [Use a logical backup device →](<07_Use_a_logical_backup_device.md>) · section 6/9 of [Backup Devices (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - This article describes backup devices for a SQL Server database, including terminology and working with backup devices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The basic [BACKUP](<../backup_transact_sql/_index.md>) syntax for specifying a backup tape using the physical device name of the tape drive is:  
  
 BACKUP { DATABASE | LOG } *database_name*  
  
 TO TAPE **=** { **'**_physical_backup_device_name_**'** | **@**_physical_backup_device_name_var_ }  
  
 For example:  
  
```sql  
BACKUP LOG AdventureWorks2022   
   TO TAPE = '\\.\tape0';  
GO  
```  
  
 To specify a physical tape device in a [RESTORE](<../restore_statements_transact_sql/_index.md>) statement, the basic syntax is:  
  
 RESTORE { DATABASE | LOG } *database_name*  
  
 FROM TAPE **=** { **'**_physical_backup_device_name_**'** | **@**_physical_backup_device_name_var_ }  
  
###  <a name="TapeOptions"></a> Tape-Specific BACKUP and RESTORE options (Transact-SQL)  
 To facilitate tape management, the BACKUP statement provides the following tape-specific options:  
  
-   { NOUNLOAD | **UNLOAD** }  
  
     You can control whether a backup tape is unloaded automatically from the tape drive after a backup or restore operation. UNLOAD/NOUNLOAD is a session setting that persists for the life of the session or until it is reset by specifying the alternative.  
  
-   { **REWIND** | NOREWIND }  
  
     You can control whether SQL Server keeps the tape remains open after the backup or restore operation or releases and rewinds the tape after it fills. The default behavior is to rewind the tape (REWIND).  
  
> **Note**
> For more information about the BACKUP syntax and arguments, see [BACKUP &#40;Transact-SQL&#41;](<../backup_transact_sql/_index.md>). For more information about the RESTORE syntax and arguments, see [RESTORE &#40;Transact-SQL&#41;](<../restore_statements_transact_sql/_index.md>) and [RESTORE Arguments &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-arguments-transact-sql), respectively.  
  
###  <a name="OpenTapes"></a> Managing open tapes  
 To view a list of open tape devices and the status of mount requests, query the [sys.dm_io_backup_tapes](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-io-backup-tapes-transact-sql) dynamic management view. This view shows all the open tapes. These include in-use tapes that are temporarily idle while they wait for the next BACKUP or RESTORE operation.  
  
 If a tape has been accidentally left open, the fastest way to release the tape is by using the following command: RESTORE REWINDONLY FROM TAPE **=**_backup_device_name_. For more information, see [RESTORE REWINDONLY &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-rewindonly-transact-sql).

## Using the Azure Blob Storage

SQL Server Backups can be written to Azure Blob Storage.  For more information on how to use Azure Blob Storage for your backups, see [SQL Server Backup and Restore with Microsoft Azure Blob Storage](<../sql_server_backup_and_restore_with_microsoft.md>).
