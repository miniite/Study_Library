---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/database_backup_restore"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/linux/business-continuity/backup-restore/database-backup-restore"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Back up and restore SQL Server databases on Linux

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/linux/business-continuity/backup-restore/database-backup-restore)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to back up and restore SQL Server databases on Linux. Also learn how to back up and restore with SQL Server Management Studio (SSMS).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/linux/business-continuity/backup-restore/database-backup-restore](https://learn.microsoft.com/en-us/sql/linux/business-continuity/backup-restore/database-backup-restore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) on Linux

You can back up SQL Server databases on Linux in many ways. On a Linux server, you can use the [sqlcmd utility](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility) to connect to the SQL Server and back up databases. From Windows, you can connect to SQL Server on Linux and back up databases with the user interface. The backup functionality is the same across platforms. For example, you can back up databases locally, to remote drives, or to [SQL Server backup to URL for Azure Blob Storage](<sql_server_backup_to_url/_index.md>).

> **Important**
> SQL Server on Linux only supports backing up to Azure Blob Storage with block blobs. Using a storage key for backup and restore uses a page blob, which isn't supported. Use a shared access signature (SAS) instead. For information on block blobs versus page blobs, see [Backup to block blob vs. page blob](<sql_server_backup_to_url/_index.md>).

## Back up a database

In the following example, **`sqlcmd`** connects to the local SQL Server instance and takes a full backup of a user database called `demodb`.

```bash
sqlcmd -S localhost -U sa -Q "BACKUP DATABASE [demodb] TO DISK = N'/var/opt/mssql/data/demodb.bak' WITH NOFORMAT, NOINIT, NAME = 'demodb-full', SKIP, NOREWIND, NOUNLOAD, STATS = 10"
```

When you run the command, SQL Server prompts for a password. After you enter the password, the shell returns the results of the backup progress. For example:

```output
Password:
10 percent processed.
21 percent processed.
32 percent processed.
40 percent processed.
51 percent processed.
61 percent processed.
72 percent processed.
80 percent processed.
91 percent processed.
Processed 296 pages for database 'demodb', file 'demodb' on file 1.
100 percent processed.
Processed 2 pages for database 'demodb', file 'demodb_log' on file 1.
BACKUP DATABASE successfully processed 298 pages in 0.064 seconds (36.376 MB/sec).
```

### Back up the transaction log

If your database is in the full recovery model, you can also back up the transaction log for more granular restore options. In the following example, **`sqlcmd`** connects to the local SQL Server instance and takes a transaction log backup.

```bash
sqlcmd -S localhost -U sa -Q "BACKUP LOG [demodb] TO DISK = N'/var/opt/mssql/data/demodb_LogBackup.bak' WITH NOFORMAT, NOINIT, NAME = N'demodb_LogBackup', NOSKIP, NOREWIND, NOUNLOAD, STATS = 5"
```

## Restore a database

In the following example, **`sqlcmd`** connects to the local instance of SQL Server and restores the demodb database. The `NORECOVERY` option allows additional restores of log file backups. If you don't plan to restore extra log files, remove the `NORECOVERY` option.

```bash
sqlcmd -S localhost -U sa -Q "RESTORE DATABASE [demodb] FROM DISK = N'/var/opt/mssql/data/demodb.bak' WITH FILE = 1, NOUNLOAD, REPLACE, NORECOVERY, STATS = 5"
```

> **Tip**
> If you accidentally use `NORECOVERY` but don't have additional log file backups, run the command `RESTORE DATABASE demodb` with no additional parameters. This command finishes the restore and leaves your database operational.

### Restore the transaction log

The following command restores the previous transaction log backup.

```bash
sqlcmd -S localhost -U sa -Q "RESTORE LOG demodb FROM DISK = N'/var/opt/mssql/data/demodb_LogBackup.bak'"
```

## Backup and restore with SQL Server Management Studio (SSMS)

You can use [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms) from a Windows computer to connect to a Linux database and take a backup through the user interface.

> **Note**
> Install the latest version of [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/install/install). For more information on how to use SSMS, see [Use SQL Server Management Studio on Windows to manage SQL Server on Linux](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-manage-ssms).

The following steps walk through taking a backup with SSMS.

1. Start SSMS and connect to your SQL Server on Linux instance.

1. In **Object Explorer**, right-click your database, select **Tasks**, and then select **Back Up...**.

1. In the **Backup Database** dialog, verify the parameters and options, and select **OK**.

SQL Server completes the database backup.

### Restore with SQL Server Management Studio (SSMS)

The following steps walk you through restoring a database with SSMS.

1. In SSMS, right-click **Databases** and select **Restore Database...**.

1. Under **Source**, select **Device:** and then select the ellipsis (***...***).

1. Locate your database backup file and select **OK**.

1. Under **Restore plan**, verify the backup file and settings. Select **OK**.

1. SQL Server restores the database.

## Related content

- [Create a full database backup](<create_a_full_database_backup_sql_server/_index.md>)
- [Back up a transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-a-transaction-log-sql-server)
- [BACKUP (Transact-SQL)](<backup_transact_sql/_index.md>)
- [SQL Server backup to URL for Azure Blob Storage](<sql_server_backup_to_url/_index.md>)

## ![](<../../_media/edit_topic_pencil_4319fd.svg>) Contribute to SQL documentation

Did you know that you can edit SQL content yourself? If you do so, not only do you help improve our documentation, but you also get credited as a contributor to the page.

For more information, see [Edit Microsoft Learn documentation](https://learn.microsoft.com/en-us/sql/sql-server/sql-server-docs-contribute).
