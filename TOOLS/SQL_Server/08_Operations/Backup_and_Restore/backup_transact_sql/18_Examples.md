---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/backup_transact_sql/18_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BACKUP (Transact-SQL) - Examples

[← Security](<17_Security.md>) · [Related content →](<19_Related_content.md>) · section 18/23 of [BACKUP (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 18/23)** - BACKUP (Transact-SQL) backs up a SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section contains the following examples:

- A. [Back up a complete database](#backing_up_db)
- B. [Back up the database and log](#backing_up_db_and_log)
- C. [Create a full file backup of the secondary filegroups](#full_file_backup)
- D. [Create a differential file backup of the secondary filegroups](#differential_file_backup)
- E. [Create and backing up to a single-family mirrored media set](#create_single_family_mirrored_media_set)
- F. [Create and backing up to a multifamily mirrored media set](#create_multifamily_mirrored_media_set)
- G. [Back up to an existing mirrored media set](#existing_mirrored_media_set)
- H. [Create a compressed backup in a new media set](#creating_compressed_backup_new_media_set)
- I. [Back up to Azure Blob Storage](#url)
- J. [Back up to S3-compatible object storage](#j-back-up-to-s3-compatible-object-storage)
- K. [Track the progress of backup statement](#backup_progress)

> **Note**
> The backup how-to articles contain additional examples. For more information, see [Backup overview (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/backup-overview-sql-server).

<a id="backing_up_db"></a>

### A. Back up a complete database

The following example backs up the `AdventureWorks2025` database to a disk file.

```sql
BACKUP DATABASE AdventureWorks2022
TO DISK = 'Z:\SQLServerBackups\AdvWorksData.bak'
WITH FORMAT;
GO
```

<a id="backing_up_db_and_log"></a>

### B. Back up the database and log

The following example backups up the `AdventureWorks2025` sample database, which uses the simple recovery model by default. To support log backups, the `AdventureWorks2025` database is modified to use the full recovery model.

Next, the example uses [sp_addumpdevice](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-addumpdevice-transact-sql) to create a logical [backup device](<../backup_devices_sql_server/_index.md>) for backing up data, `AdvWorksData`, and creates another logical backup device for backing up the log, `AdvWorksLog`.

The example then creates a full database backup to `AdvWorksData`, and after a period of update activity, backs up the log to `AdvWorksLog`.

```sql
-- To permit log backups, before the full database backup, modify the database
-- to use the full recovery model.
USE master;
GO

ALTER DATABASE AdventureWorks2022 SET RECOVERY FULL;
GO

-- Create AdvWorksData and AdvWorksLog logical backup devices.
USE master;
GO

EXECUTE sp_addumpdevice 'disk', 'AdvWorksData', 'Z:\SQLServerBackups\AdvWorksData.bak';
GO

EXECUTE sp_addumpdevice 'disk', 'AdvWorksLog', 'X:\SQLServerBackups\AdvWorksLog.bak';
GO

-- Back up the full AdventureWorks2022 database.
BACKUP DATABASE AdventureWorks2022 TO AdvWorksData;
GO

-- Back up the AdventureWorks2022 log.
BACKUP LOG AdventureWorks2022 TO AdvWorksLog;
GO
```

> **Note**
> For a production database, back up the log regularly. Log backups should be frequent enough to provide sufficient protection against data loss.

<a id="full_file_backup"></a>

### C. Create a full file backup of the secondary filegroups

The following example creates a full file backup of every file in both of the secondary filegroups.

```sql
--Back up the files in SalesGroup1:
BACKUP DATABASE Sales
    FILEGROUP = 'SalesGroup1', FILEGROUP = 'SalesGroup2'
    TO DISK = 'Z:\SQLServerBackups\SalesFiles.bck';
GO
```

<a id="differential_file_backup"></a>

### D. Create a differential file backup of the secondary filegroups

The following example creates a differential file backup of every file in both of the secondary filegroups.

```sql
--Back up the files in SalesGroup1:
BACKUP DATABASE Sales
FILEGROUP = 'SalesGroup1', FILEGROUP = 'SalesGroup2'
TO DISK = 'Z:\SQLServerBackups\SalesFiles.bck'
WITH DIFFERENTIAL;
GO
```

<a id="create_single_family_mirrored_media_set"></a>

### E. Create and backing up to a single-family mirrored media set

The following example creates a mirrored media set containing a single media family and four mirrors and backs up the `AdventureWorks2025` database to them.

```sql
BACKUP DATABASE AdventureWorks2022
TO TAPE = '\\.\tape0'
MIRROR TO TAPE = '\\.\tape1'
MIRROR TO TAPE = '\\.\tape2'
MIRROR TO TAPE = '\\.\tape3'
WITH FORMAT, MEDIANAME = 'AdventureWorksSet0';
```

<a id="create_multifamily_mirrored_media_set"></a>

### F. Create and backing up to a multifamily mirrored media set

The following example creates a mirrored media set in which each mirror consists of two media families. The example then backs up the `AdventureWorks2025` database to both mirrors.

```sql
BACKUP DATABASE AdventureWorks2022
TO TAPE = '\\.\tape0', TAPE = '\\.\tape1'
MIRROR TO TAPE = '\\.\tape2', TAPE = '\\.\tape3'
WITH FORMAT, MEDIANAME = 'AdventureWorksSet1';
```

<a id="existing_mirrored_media_set"></a>

### G. Back up to an existing mirrored media set

The following example appends a backup set to the media set created in the preceding example.

```sql
BACKUP LOG AdventureWorks2022
TO TAPE = '\\.\tape0', TAPE = '\\.\tape1'
MIRROR TO TAPE = '\\.\tape2', TAPE = '\\.\tape3'
WITH NOINIT, MEDIANAME = 'AdventureWorksSet1';
```

> **Note**
> `NOINIT`, which is the default, is shown here for clarity.

<a id="creating_compressed_backup_new_media_set"></a>

### H. Create a compressed backup in a new media set

The following example formats the media, creating a new media set, and performs a compressed full backup of the `AdventureWorks2025` database.

```sql
BACKUP DATABASE AdventureWorks2022
    TO DISK = 'Z:\SQLServerBackups\AdvWorksData.bak'
    WITH FORMAT, COMPRESSION;
```

<a id="url"></a>

### I. Back up to Microsoft Azure Blob Storage

This example performs a full database backup of `Sales` to Azure Blob Storage. The storage Account name is `mystorageaccount`. The container is called `myfirstcontainer`. A stored access policy has already been created with read, write, delete, and list rights. The SQL Server credential, `https://mystorageaccount.blob.core.windows.net/myfirstcontainer`, was created using a Shared Access Signature that is associated with the Stored Access Policy. For information on SQL Server backup to Azure Blob Storage, see [SQL Server backup and restore with Azure Blob Storage](<../sql_server_backup_and_restore_with_microsoft.md>) and [SQL Server backup to URL for Azure Blob Storage](<../sql_server_backup_to_url/_index.md>).

```sql
BACKUP DATABASE Sales
TO URL = 'https://mystorageaccount.blob.core.windows.net/myfirstcontainer/Sales.bak'
WITH STATS = 5;
```

You can also back up your database into multiple stripes, and it would look like this:

```sql
BACKUP DATABASE Sales
TO URL = 'https://mystorageaccount.blob.core.windows.net/myfirstcontainer/Sales-01.bak',
URL = 'https://mystorageaccount.blob.core.windows.net/myfirstcontainer/Sales-02.bak',
URL = 'https://mystorageaccount.blob.core.windows.net/myfirstcontainer/Sales-03.bak',
URL = 'https://mystorageaccount.blob.core.windows.net/myfirstcontainer/Sales-04.bak'
WITH COPY_ONLY;
```

### J. Back up to S3-compatible object storage

**Applies to:** SQL Server 2022 (16.x) and later versions.

This example performs a full backup database of the `Sales` database to S3-compatible object storage platform. The name of the credential isn't required in the statement or to match the exact URL path, but performs a lookup for the proper credential on the URL provided. For more information, see [Back up and restore SQL Server with S3-compatible object storage](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-backup-and-restore-with-s3-compatible-object-storage).

```sql
BACKUP DATABASE Sales
TO URL = 's3://10.10.10.10:8787/sqls3backups/sales_01.bak',
URL = 's3://10.10.10.10:8787/sqls3backups/sales_02.bak',
URL = 's3://10.10.10.10:8787/sqls3backups/sales_03.bak'
WITH FORMAT, STATS = 10, COMPRESSION;
```

<a id="backup_progress"></a>

### K. Track the progress of backup statement

The following query returns information about the currently running backup statements:

```sql
SELECT a.text AS query,
       start_time,
       percent_complete,
       dateadd(second, estimated_completion_time / 1000, getdate()) AS eta
FROM sys.dm_exec_requests AS r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) AS a
WHERE r.command LIKE 'BACKUP%';
```
