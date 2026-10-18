---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_devices_sql_server"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Backup Devices (SQL Server)

**Learn page, split into 9 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes backup devices for a SQL Server database, including terminology and working with backup devices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-devices-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)
  During a backup operation on a SQL Server database, the backed up data (the *backup*) is written to a physical backup device. This physical backup device is initialized when the first backup in a media set is written to it. Backups on a set of one or more backup devices compose a single media set.

## Sections (read in order)

1. [Terms and definitions](<01_Terms_and_definitions.md>)
2. [Using disk backup devices](<02_Using_disk_backup_devices.md>)
3. [Specify a backup file using its physical name (Transact-SQL)](<03_Specify_a_backup_file_using_its_ph.md>)
4. [Specify the disk backup file path](<04_Specify_the_disk_backup_file_path.md>)
5. [Using tape devices](<05_Using_tape_devices.md>)
6. [Specify a backup tape using its physical name (Transact-SQL)](<06_Specify_a_backup_tape_using_its_ph.md>)
7. [Use a logical backup device](<07_Use_a_logical_backup_device.md>)
8. [Related tasks](<08_Related_tasks.md>)
9. [Related content](<09_Related_content.md>)
