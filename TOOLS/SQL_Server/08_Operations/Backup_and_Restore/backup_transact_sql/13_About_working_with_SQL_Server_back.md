---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/13_About_working_with_SQL_Server_back"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - About working with SQL Server backups

[← Arguments - Log-specific options](<12_Arguments_Log_specific_options.md>) · [Additional considerations about BACKUP options →](<14_Additional_considerations_about_BA.md>) · section 13/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section introduces the following essential backup concepts:

[Backup Types](#Backup_Types)
[Transaction Log Truncation](#Tlog_Truncation)
[Formatting Backup Media](#Formatting_Media)
[Working with Backup Devices and Media Sets](#Backup_Devices_and_Media_Sets)
[Restoring SQL Server Backups](#Restoring_Backups)

> **Note**
> For an introduction to backup in SQL Server, see [Backup overview (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-overview-sql-server).

<a id="Backup_Types"></a>

### Backup types

The supported backup types depend on the recovery model of the database, as follows

- All recovery models support full and differential backups of data.

  | Scope of backup | Backup types |
  | --- | --- |
  | Whole database | [Database backups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/full-database-backups-sql-server) cover the whole database.<br /><br />Optionally, each database backup can serve as the base of a series of one or more [differential database backups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/differential-backups-sql-server). |
  | Partial database | [Partial backups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/partial-backups-sql-server) cover read/-write filegroups and, possibly, one or more read-only files or filegroups.<br /><br />Optionally, each partial backup can serve as the base of a series of one or more [differential partial backups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/differential-backups-sql-server). |
  | File or filegroup | [File backups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/full-file-backups-sql-server) cover one or more files or filegroups, and are relevant only for databases that contain multiple filegroups. Under the simple recovery model, file backups are essentially restricted to read-only secondary filegroups.<br />Optionally, each file backup can serve as the base of a series of one or more [differential file backups](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/differential-backups-sql-server). |

- Under the full recovery model or bulk-logged recovery model, conventional backups also include sequential *transaction log backups* (or *log backups*), which are required. Each log backup covers the portion of the transaction log that was active when the backup was created, and it includes all log records not backed up in a previous log backup.

  To minimize work-loss exposure, at the cost of administrative overhead, you should schedule frequent log backups. Scheduling differential backups between full backups can reduce restore time by reducing the number of log backups you have to restore after restoring the data.

  We recommend that you put log backups on a separate volume than the database backups.

  > **Note**
  > Before you can create the first log backup, you must create a full backup.

- A *copy-only backup* is a special-purpose full backup or log backup that is independent of the normal sequence of conventional backups. To create a copy-only backup, specify the `COPY_ONLY` option in your `BACKUP` statement. For more information, see [Copy-only backups](<../copy_only_backups_sql_server.md>).

<a id="Tlog_Truncation"></a>

### Transaction log truncation

To avoid filling up the transaction log of a database, routine backups are essential. Under the simple recovery model, log truncation occurs automatically after you back up the database, and under the full recovery model, after you back up the transaction log. However, sometimes the truncation process can be delayed. For information about factors that can delay log truncation, see [The transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/logs/the-transaction-log-sql-server).

> **Note**
> The `BACKUP LOG WITH NO_LOG` and `WITH TRUNCATE_ONLY` options have been discontinued. If you're using the full or bulk-logged recovery model recovery and you must remove the log backup chain from a database, switch to the simple recovery model. For more information, see [View or change the recovery model of a database (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/view-or-change-the-recovery-model-of-a-database-sql-server).

<a id="Formatting_Media"></a>

<a id="formatting-backup-media"></a>

### Format backup media

Backup media is formatted by a `BACKUP` statement if and only if any of the following is true:

- The `FORMAT` option is specified.
- The media is empty.
- The operation is writing a continuation tape.

<a id="Backup_Devices_and_Media_Sets"></a>

### Work with backup devices and media sets

#### Backup devices in a striped media set (a stripe set)

A *stripe set* is a set of disk files on which data is divided into blocks and distributed in a fixed order. The number of backup devices used in a stripe set must stay the same (unless the media is reinitialized with `FORMAT`).

The following example writes a backup of the `AdventureWorks2025` database to a new striped media set that uses three disk files.

```sql
BACKUP DATABASE AdventureWorks2022
TO DISK = 'X:\SQLServerBackups\AdventureWorks1.bak',
DISK = 'Y:\SQLServerBackups\AdventureWorks2.bak',
DISK = 'Z:\SQLServerBackups\AdventureWorks3.bak'
WITH FORMAT,
    MEDIANAME = 'AdventureWorksStripedSet0',
    MEDIADESCRIPTION = 'Striped media set for AdventureWorks2022 database';
GO
```

After a backup device is defined as part of a stripe set, it can't be used for a single-device backup unless FORMAT is specified. Similarly, a backup device that contains nonstriped backups can't be used in a stripe set unless FORMAT is specified. To split a striped backup set, use FORMAT.

If both `MEDIANAME` or `MEDIADESCRIPTION` aren't specified when a media header is written, the media header field corresponding to the blank item is empty.

#### Work with a mirrored media set

Typically, backups are unmirrored, and `BACKUP` statements simply include a `TO` clause. However, a total of four mirrors is possible per media set. For a mirrored media set, the backup operation writes to multiple groups of backup devices. Each group of backup devices comprises a single mirror within the mirrored media set. Every mirror must use the same quantity and type of physical backup devices, which must all have the same properties.

To back up to a mirrored media set, all of the mirrors must be present. To back up to a mirrored media set, specify the `TO` clause to specify the first mirror, and specify a `MIRROR TO` clause for each additional mirror.

For a mirrored media set, each `MIRROR TO` clause must list the same number and type of devices as the `TO` clause. The following example writes to a mirrored media set that contains two mirrors and uses three devices per mirror:

```sql
BACKUP DATABASE AdventureWorks2022
TO DISK = 'X:\SQLServerBackups\AdventureWorks1a.bak',
DISK = 'Y:\SQLServerBackups\AdventureWorks2a.bak',
DISK = 'Z:\SQLServerBackups\AdventureWorks3a.bak'
MIRROR TO DISK = 'X:\SQLServerBackups\AdventureWorks1b.bak',
DISK = 'Y:\SQLServerBackups\AdventureWorks2b.bak',
DISK = 'Z:\SQLServerBackups\AdventureWorks3b.bak';
GO
```

> **Important**
> This example is designed to allow you to test it on your local system. In practice, backing up to multiple devices on the same drive would hurt performance and would eliminate the redundancy for which mirrored media sets are designed.

##### Media families in mirrored media sets

Each backup device specified in the `TO` clause of a `BACKUP` statement corresponds to a media family. For example, if the `TO` clause lists three devices, `BACKUP` writes data to three media families. In a mirrored media set, every mirror must contain a copy of every media family. This is why the number of devices must be identical in every mirror.

When multiple devices are listed for each mirror, the order of the devices determines which media family is written to a particular device. For example, in each of the device lists, the second device corresponds to the second media family. For the devices in the previous example, the correspondence between devices and media families is shown in the following table.

| Mirror | Media family 1 | Media family 2 | Media family 3 |
| --- | --- | --- | --- |
| 0 | `Z:\AdventureWorks1a.bak` | `Z:\AdventureWorks2a.bak` | `Z:\AdventureWorks3a.bak` |
| 1 | `Z:\AdventureWorks1b.bak` | `Z:\AdventureWorks2b.bak` | `Z:\AdventureWorks3b.bak` |

A media family must always be backed up onto the same device within a specific mirror. Therefore, each time you use an existing media set, list the devices of each mirror in the same order as they were specified when the media set was created.

For more information about mirrored media sets, see [Mirrored Backup Media Sets (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/mirrored-backup-media-sets-sql-server). For more information about media sets and media families in general, see [Media sets, media families, and backup sets (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/media-sets-media-families-and-backup-sets-sql-server).

<a id="Restoring_Backups"></a>

### Restore SQL Server backups

To restore a database and, optionally, recover it to bring it online, or to restore a file or filegroup, use either the Transact-SQL [RESTORE](<../restore_statements_transact_sql/_index.md>) statement or the SQL Server Management Studio **Restore** tasks. For more information, see [Restore and recovery overview (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/restore-and-recovery-overview-sql-server).

<a id="Additional_Considerations"></a>
