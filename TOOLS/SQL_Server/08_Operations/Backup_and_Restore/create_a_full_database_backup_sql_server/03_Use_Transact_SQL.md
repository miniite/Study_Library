---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/create_a_full_database_backup_sql_server/03_Use_Transact_SQL"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a full database backup - Use Transact-SQL

[← Use SQL Server Management Studio](<02_Use_SQL_Server_Management_Studio.md>) · [PowerShell →](<04_PowerShell.md>) · section 3/6 of [Create a full database backup](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to create a full database backup in SQL Server by using SQL Server Management Studio, Transact-SQL, or PowerShell.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a full database backup by running the `BACKUP DATABASE` statement. Specify:

- The name of the database to back up.
- The backup device where the full database backup is written.

The basic Transact-SQL syntax for a full database backup is:

```syntaxsql
BACKUP DATABASE <database>
TO <backup_device> [ , ...n ]
[ WITH <with_options> [ , ...o ] ];
```

| Option | Description |
| --- | --- |
| `<database>` | The database to back up. |
| `<backup_device> [ , ...n ]` | Specifies 1 to 64 backup devices to use for the backup operation. Specify a physical backup device, or specify a corresponding logical backup device if one is already defined. To specify a physical backup device, use the `DISK`, `TAPE`, or `URL` option:<br /><br />{ `DISK` &#124; `TAPE` &#124; `URL` } = *physical_backup_device_name*<br /><br />Use `URL` to back up to Azure Blob Storage or S3-compatible object storage. For more information, see [Backup Devices (SQL Server)](<../backup_devices_sql_server/_index.md>). |
| `WITH <with_options> [ , ...n ]` | Used to specify one or more options, *n*. Some of the basic `WITH` options are described in the following list. |

Optionally, specify one or more `WITH` options. A few basic `WITH` options are described here. For information about all `WITH` options, see [BACKUP](<../backup_transact_sql/_index.md>).

Basic backup set `WITH` options:

- **{ COMPRESSION | NO_COMPRESSION }**. SQL Server specifies whether [backup compression](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-compression-sql-server) is performed on the backup, overriding the server-level default.

- **ENCRYPTION (ALGORITHM, SERVER CERTIFICATE | ASYMMETRIC KEY)**. In SQL Server 2014 or later, specifies the encryption algorithm to use, and the certificate or asymmetric key to use to secure the encryption.

- **DESCRIPTION = { '*text*' | *@text_variable* }**. Specifies the free-form text that describes the backup set. The string can have a maximum of 255 characters.

- **NAME = { *backup_set_name* | *@backup_set_name_var* }**. Specifies the name of the backup set. Names can have a maximum of 128 characters. If you don't specify `NAME`, it's blank.

By default, `BACKUP` appends the backup to an existing media set, preserving existing backup sets. To explicitly specify this configuration, use the `NOINIT` option. For information about appending to existing backup sets, see [Media sets, media families, and backup sets (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/media-sets-media-families-and-backup-sets-sql-server).

To format the backup media, use the `FORMAT` option:

**FORMAT [ , MEDIANAME = { *media_name* | *@media_name_variable* } ] [ , MEDIADESCRIPTION = { *text* | *@text_variable* } ]**

Use the `FORMAT` clause when you use media for the first time, or when you want to overwrite all existing data. Optionally, assign the new media a media name and description.

> **Important**
> Be cautious when you use the `FORMAT` clause of the `BACKUP` statement because this option destroys any backups previously stored on the backup media.

<a id="TsqlExample"></a>

### Examples

For the following examples, create a test database by using the following Transact-SQL code:

```sql
USE master;
GO

CREATE DATABASE [SQLTestDB];
GO

USE [SQLTestDB];
GO

CREATE TABLE SQLTest
(
    ID INT NOT NULL PRIMARY KEY,
    c1 VARCHAR (100) NOT NULL,
    dt1 DATETIME DEFAULT GETDATE() NOT NULL
);
GO

USE [SQLTestDB];
GO

INSERT INTO SQLTest (ID, c1) VALUES (1, 'test1');
INSERT INTO SQLTest (ID, c1) VALUES (2, 'test2');
INSERT INTO SQLTest (ID, c1) VALUES (3, 'test3');
INSERT INTO SQLTest (ID, c1) VALUES (4, 'test4');
INSERT INTO SQLTest (ID, c1) VALUES (5, 'test5');
GO

SELECT *
FROM SQLTest;
GO
```

#### A. Back up to a disk device

The following example backs up the complete `SQLTestDB` database to disk. It uses `FORMAT` to create a new media set.

```sql
USE SQLTestDB;
GO

BACKUP DATABASE SQLTestDB
TO DISK = 'c:\tmp\SQLTestDB.bak'
WITH FORMAT,
     MEDIANAME = 'SQLServerBackups',
     NAME = 'Full Backup of SQLTestDB';
GO
```

#### B. Back up to a tape device

The following example backs up the complete `SQLTestDB` database to tape. It appends the backup to the previous backups.

```sql
USE SQLTestDB;
GO

BACKUP DATABASE SQLTestDB
TO TAPE = '\\.\Tape0'
WITH NOINIT,
     NAME = 'Full Backup of SQLTestDB';
GO
```

#### C. Back up to a logical tape device

The following example creates a logical backup device for a tape drive. The example then backs up the complete `SQLTestDB` database to that device.

```sql
-- Create a logical backup device,
-- SQLTestDB_Bak_Tape, for tape device \\.\tape0.
USE master;
GO

EXECUTE sp_addumpdevice 'tape', 'SQLTestDB_Bak_Tape', '\\.\tape0';

USE SQLTestDB;
GO

BACKUP DATABASE SQLTestDB
TO SQLTestDB_Bak_Tape
WITH FORMAT,
     MEDIANAME = 'SQLTestDB_Bak_Tape',
     MEDIADESCRIPTION = '\\.\tape0',
     NAME = 'Full Backup of SQLTestDB';
GO
```

<a id="PowerShellProcedure"></a>
