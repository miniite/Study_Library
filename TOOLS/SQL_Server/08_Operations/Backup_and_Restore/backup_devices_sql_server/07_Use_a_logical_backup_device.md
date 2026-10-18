---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_devices_sql_server/07_Use_a_logical_backup_device"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Backup Devices (SQL Server) - Use a logical backup device

[← Specify a backup tape using its physical name (Transact-SQL)](<06_Specify_a_backup_tape_using_its_ph.md>) · [Related tasks →](<08_Related_tasks.md>) · section 7/9 of [Backup Devices (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - This article describes backup devices for a SQL Server database, including terminology and working with backup devices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A *logical backup device* is an optional, user-defined name that points to a specific physical backup device (a disk file or tape drive). A logical backup device lets you use indirection when referencing the corresponding physical backup device.  
  
 Defining a logical backup device involves assigning a logical name to a physical device. For example, a logical device, `AdventureWorksBackups`, could be defined to point to the `Z:\SQLServerBackups\AdventureWorks2022.bak` file or the `\\.\tape0` tape drive. Backup and restore commands can then specify `AdventureWorksBackups` as the backup device, instead of `DISK = 'Z:\SQLServerBackups\AdventureWorks2022.bak'` or `TAPE = '\\.\tape0'`.  
  
 The logical device name must be unique among all the logical backup devices on the server instance. To view the existing logical device names, query the [sys.backup_devices](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-backup-devices-transact-sql) catalog view. This view displays the name of each logical backup device and describes the type and physical file name or path of the corresponding physical backup device.  
  
 After a logical backup device is defined, in a BACKUP or RESTORE command, you can specify the logical backup device instead of the physical name of the device. For example, the following statement backs up the `AdventureWorks2025` database to the `AdventureWorksBackups` logical backup device.  
  
```sql  
BACKUP DATABASE AdventureWorks2022   
   TO AdventureWorksBackups;  
GO  
```  
  
> **Note**
> In a given BACKUP or RESTORE statement, the logical backup device name and the corresponding physical backup device name are interchangeable.  
  
 One advantage of using a logical backup device is that it is simpler to use than a long path. Using a logical backup device can help if you plan to write a series of backups to the same path or to a tape device. Logical backup devices are especially useful for identifying tape backup devices.  
  
 A backup script can be written to use a particular logical backup device. This lets you switch to a new physical backup devices without updating the script. Switching involves the following process:  
  
1.  Dropping the original logical backup device.  
  
2.  Defining a new logical backup device that uses the original logical device name but maps to a different physical backup device. Logical backup devices are especially useful for identifying tape backup devices.

## Mirrored backup media sets

Mirroring of backup media sets reduces the effect of backup-device malfunctions. These malfunctions are especially serious because backups are the last line of defense against data loss. As the sizes of databases grow, the probability increases that a failure of a backup device or media will make a backup nonrestorable. Mirroring backup media increases the reliability of backups by providing redundancy for the physical backup device. For more information, see [Mirrored Backup Media Sets &#40;SQL Server&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/mirrored-backup-media-sets-sql-server).  
  
> **Note**
> Mirrored backup media sets are supported only in SQL Server 2005 Enterprise edition and later versions.

## Archive SQL Server backups

We recommend that you use a file system backup utility to archive the disk backups and that you store the archives off-site. Using disk has the advantage that you use the network to write the archived backups onto an off-site disk. Azure Blob Storage can be used as off-site archival option.  You can either upload your disk backups, or directly write the backups to Azure Blob Storage.  
  
 Another common archiving approach is to write SQL Server backups onto a local backup disk, archive them to tape, and then store the tapes off-site.
