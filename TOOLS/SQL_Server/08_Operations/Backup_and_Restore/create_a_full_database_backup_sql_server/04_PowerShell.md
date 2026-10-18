---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/create_a_full_database_backup_sql_server/04_PowerShell"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a full database backup - PowerShell

[← Use Transact-SQL](<03_Use_Transact_SQL.md>) · [Related tasks →](<05_Related_tasks.md>) · section 4/6 of [Create a full database backup](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to create a full database backup in SQL Server by using SQL Server Management Studio, Transact-SQL, or PowerShell.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/create-a-full-database-backup-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the `Backup-SqlDatabase` cmdlet. To explicitly indicate a full database backup, specify the `-BackupAction` parameter with its default value, `Database`. This parameter is optional for full database backups.

If you open a PowerShell window from within SSMS to connect to the SQL Server Database Engine, you can omit the credential portion because your credential in SSMS automatically establishes the connection between PowerShell and Database Engine.

> **Note**
> This example requires the `SqlServer` module. For more information, see [SQL Server PowerShell Provider](https://learn.microsoft.com/en-us/powershell/sql-server/sql-server-powershell-provider).

### Examples

#### A. Full backup (local)

The following example creates a full database backup of the `<myDatabase>` database to the default backup location of the server instance `Computer\Instance`. Optionally, this example specifies `-BackupAction Database`.

For full syntax examples, see [Backup-SqlDatabase](https://learn.microsoft.com/en-us/powershell/module/sqlserver/backup-sqldatabase).

```powershell
$credential = Get-Credential

Backup-SqlDatabase -ServerInstance Computer[\Instance] -Database <myDatabase> -BackupAction Database -Credential $credential
```

#### B. Full backup to Azure

The following example creates a full backup of the database `<myDatabase>` on the `<myServer>` instance to Blob Storage. A stored access policy is created with read, write, and list rights. The SQL Server credential, `https://<myStorageAccount>.blob.core.windows.net/<myContainer>`, is created by using a shared access signature associated with the stored access policy. The command uses the `$backupFile` parameter to specify the location (URL) and the backup file name.

```powershell
$credential = Get-Credential
$container = 'https://<myStorageAccount>blob.core.windows.net/<myContainer>'
$fileName = '<myDatabase>.bak'
$server = '<myServer>'
$database = '<myDatabase>'
$backupFile = $container + '/' + $fileName

Backup-SqlDatabase -ServerInstance $server -Database $database -BackupFile $backupFile -Credential $credential
```

<a id="RelatedTasks"></a>
