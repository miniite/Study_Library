---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_devices_sql_server/05_Using_tape_devices"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Backup Devices (SQL Server) - Using tape devices

[← Specify the disk backup file path](<04_Specify_the_disk_backup_file_path.md>) · [Specify a backup tape using its physical name (Transact-SQL) →](<06_Specify_a_backup_tape_using_its_ph.md>) · section 5/9 of [Backup Devices (SQL Server)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - This article describes backup devices for a SQL Server database, including terminology and working with backup devices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Note**
> Support for tape backup devices will be removed in a future version of SQL Server. Avoid using this feature in new development work, and plan to modify applications that currently use this feature.  
   
 Backing up SQL Server data to tape requires that the tape drive or drives be supported by the Microsoft Windows operating system. Additionally, for the given tape drive, we recommend that you use only tapes recommended by the drive manufacturer. For more information about how to install a tape drive, see the documentation for the Windows operating system.  
  
 When a tape drive is used, a backup operation may fill one tape and continue onto another tape. Each tape contains a media header. The first media used is called the *initial tape*. Each successive tape is known as a *continuation tape* and has a media sequence number that is one higher than the previous tape. For example, a media set associated with four tape devices contains at least four initial tapes (and, if the database does not fit, four series of continuation tapes). When appending a backup set, you must mount the last tape in the series. If the last tape is not mounted, the Database Engine scans forward to the end of the mounted tape and then requires that you change the tape. At that point, mount the last tape.  
  
 Tape backup devices are used like disk devices, with the following exceptions:  
  
-   The tape device must be connected physically to the computer that is running an instance of SQL Server. Backing up to remote tape devices is not supported.  
  
-   If a tape backup device is filled during the backup operation, but more data still must be written, SQL Server prompts for a new tape and continues the backup operation after a new tape is loaded.
