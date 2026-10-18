---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/managed_backup_sp_backup_config_basic_transac"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-basic-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# managed_backup.sp_backup_config_basic (Transact-SQL)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-basic-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - Configures the SQL Server Managed Backup to Azure basic settings for a specific database or for an instance of SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-basic-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-basic-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions

Configures the SQL Server managed backup to Microsoft Azure basic settings for a specific database or for an instance of SQL Server.

> **Note**
> This procedure can be called on its own to create a basic managed backup configuration. However, if you plan to add advanced features or a custom schedule, configure those settings using [managed_backup.sp_backup_config_advanced](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-advanced-transact-sql) and [managed_backup.sp_backup_config_schedule](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-schedule-transact-sql), before enabling managed backup with this procedure.

![](<../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Syntax

```syntaxsql
managed_backup.sp_backup_config_basic
    [ [ @database_name = ] N'database_name' ]
    [ , [ @enable_backup = ] { 0 | 1 } ]
    [ , [ @container_url = ] N'container_url' ]
    [ , [ @retention_days = ] retention_days ]
    [ , [ @credential_name = ] 'sql_credential_name' ]
[ ; ]
```

## Arguments

#### [ @database_name = ] N'*database_name*'

The database name for enabling managed backup on a specific database.

If *@database_name* is set to `NULL`, the settings are at instance level (applies to all new databases created on the instance).

#### [ @enable_backup = ] { 0 | 1 }

Enable or disable SQL Server managed backup to Microsoft Azure for the specified database. *@enable_backup* is **bit**.

Required parameter when configuring SQL Server managed backup to Microsoft Azure for the first instance of SQL Server. If you're changing an existing SQL Server managed backup to Microsoft Azure configuration, this parameter is optional. In that case, any configuration values not specified retain their existing values.

For more information, see [Enable SQL Server managed backup to Azure](<../../08_Operations/Backup_and_Restore/enable_sql_server_managed_backup_to_microsoft/_index.md>).

#### [ @container_url = ] N'*container_url*'

A URL that indicates the location of the backup. When *@credential_name* is `NULL`, this URL is a shared access signature (SAS) URL to a blob container in Azure Storage, and the backups use the new backup to block blob functionality. For more information, review [Grant limited access to Azure Storage resources using shared access signatures (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview). When *@credential_name* is specified, then this is a storage account URL, and the backups use the deprecated backup to page blob functionality.

If the SAS URL has the SAS token included, you must separate it from the SAS token at the question mark, and don't include the question mark.

For example, `https://managedbackupstorage.blob.core.windows.net/backupcontainer?sv=2014-02-14&sr=c&sig=xM2LXVo1Erqp7LxQ%9BxqK9QC6%5Qabcd%9LKjHGnnmQWEsDf%5Q%se=2015-05-14T14%3B93%4V20X&sp=rwdl` results in the following two values:

| Type | Output |
| --- | --- |
| **Container URL** | `https://managedbackupstorage.blob.core.windows.net/backupcontainer` |
| **SAS token** | `sv=2014-02-14&sr=c&sig=xM2LXVo1Erqp7LxQ%9BxqK9QC6%5Qabcd%9LKjHGnnmQWEsDf%5Q%se=2015-05-14T14%3B93%4V20X&sp=rwdl` |

> **Note**
> Only a SAS URL is supported for this parameter at this time.

#### [ @retention_days = ] *retention_days*

The retention period for the backup files in days. *@retention_days* is **int**. This is a required parameter when configuring SQL Server managed backup to Microsoft Azure for the first time on the instance of SQL Server. When you change the SQL Server managed backup to Microsoft Azure configuration, this parameter is optional. If not specified then the existing configuration values are retained.

#### [ @credential_name = ] '*sql_credential_name*'

The name of the SQL credential used to authenticate to the Azure storage account. *@credential_name* is **sysname**. When specified, the backup is stored to a page blob. If this parameter is `NULL`, the backup is stored as a block blob. Backing up to page blob is deprecated, so it's preferred to use the new block blob backup functionality. When used to change the SQL Server managed backup to Microsoft Azure configuration, this parameter is optional. If not specified, then the existing configuration values are retained.

> **Warning**
> The *@credential_name* parameter isn't supported at this time. Only backup to block blob is supported, which requires this parameter to be `NULL`.

## Return code values

`0` (success) or `1` (failure).

## Permissions

Requires membership in the **db_backupoperator** database role, with ALTER ANY CREDENTIAL permissions, and EXECUTE permissions on the `sp_delete_backuphistory` stored procedure.

## Examples

### A. Create storage account container and SAS URL

You can create both the storage account container and the shared access signature (SAS) URL by using the latest Azure PowerShell commands. The following example creates a new container `myContainer` in the `mystorageaccount` storage account, and then obtains a SAS URL for it with full permissions.

For more information about shared access signatures, see [Grant limited access to Azure Storage resources using shared access signatures (SAS)](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview). For an example PowerShell script, see [Create a Shared Access Signature](<../../08_Operations/Backup_and_Restore/sql_server_backup_to_url/_index.md>).

```powershell
$context = New-AzureStorageContext -StorageAccountName mystorageaccount -StorageAccountKey (Get-AzureStorageKey -StorageAccountName mystorageaccount).Primary
New-AzureStorageContainer -Name myContainer -Context $context
New-AzureStorageContainerSASToken -Name myContainer -Permission rwdl -FullUri -Context $context
```

### B. Enable SQL Server Managed Backup to Azure

The following example enables SQL Server managed backup to Microsoft Azure for the instance of SQL Server it's executed on, sets the retention policy to 30 days, and sets the destination to a container named `myContainer` in a storage account named `mystorageaccount`.

```sql
USE msdb;
GO

EXECUTE managed_backup.sp_backup_config_basic
    @enable_backup = 1,
    @container_url = 'https://mystorageaccount.blob.core.windows.net/myContainer',
    @retention_days = 30;
GO
```

### C. Disable SQL Server Managed Backup to Azure

The following example disables SQL Server managed backup to Microsoft Azure for the instance of SQL Server it's executed on.

```sql
USE msdb;
GO

EXECUTE managed_backup.sp_backup_config_basic @enable_backup = 0;
GO
```

## Related content

- [managed_backup.sp_backup_config_advanced (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-advanced-transact-sql)
- [managed_backup.sp_backup_config_schedule (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-schedule-transact-sql)
