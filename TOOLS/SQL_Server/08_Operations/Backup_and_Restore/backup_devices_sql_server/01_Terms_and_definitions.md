---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_devices_sql_server/01_Terms_and_definitions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Backup Devices (SQL Server) - Terms and definitions

[← overview](<_index.md>) · [Using disk backup devices →](<02_Using_disk_backup_devices.md>) · section 1/9 of [Backup Devices (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - This article describes backup devices for a SQL Server database, including terminology and working with backup devices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

backup disk  
 A hard disk or other disk storage media that contains one or more backup files. A backup file is a regular operating system file.  
  
 media set  
 An ordered collection of backup media, tapes or disk files, that uses a fixed type and number of backup devices. For more information about media sets, see [Media Sets, Media Families, and Backup Sets &#40;SQL Server&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/media-sets-media-families-and-backup-sets-sql-server).  
  
 physical backup device  
 Either a tape drive or a disk file that is provided by the operating system. A backup can be written to from 1 to 64 backup devices. If a backup requires multiple backup devices, the devices all must correspond to a single type of device (disk or tape).  
  
 SQL Server Backups can also be written to Azure Blob Storage in addition to disk or tape.
