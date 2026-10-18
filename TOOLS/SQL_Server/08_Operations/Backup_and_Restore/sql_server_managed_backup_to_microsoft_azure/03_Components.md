---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/sql_server_managed_backup_to_microsoft_azure/03_Components"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SQL Server managed backup to Microsoft Azure - Components

[← Prerequisites](<02_Prerequisites.md>) · [Backup strategy →](<04_Backup_strategy.md>) · section 3/6 of [SQL Server managed backup to Microsoft Azure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - SQL Server Managed Backup to Microsoft Azure manages and automates SQL Server backups to Microsoft Azure Blob storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/sql-server-managed-backup-to-microsoft-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Transact-SQL is the main interface to interact with SQL Server managed backup to Microsoft Azure. System stored procedures are used for enabling, configuring, and monitoring SQL Server managed backup to Microsoft Azure. System functions are used to retrieve existing configuration settings, parameter values, and backup file information. Extended events are used to surface errors and warnings. Alert mechanisms are enabled through SQL Agent jobs and SQL Server Policy Based Management. The following list of objects include a description of their functionality in relation to SQL Server managed backup to Microsoft Azure.

PowerShell cmdlets are also available to configure SQL Server managed backup to Microsoft Azure. SQL Server Management Studio supports restoring backups created by SQL Server managed backup to Microsoft Azure by using the **Restore Database** task.

| System object | Description |
| --- | --- |
| `msdb` | Stores the metadata, backup history for all the backups created by SQL Server managed backup to Microsoft Azure. |
| [managed_backup.sp_backup_config_basic](<../../../07_Monitoring_and_Troubleshooting/System_Objects_Reference/managed_backup_sp_backup_config_basic_transac.md>) | Enables SQL Server managed backup to Microsoft Azure. |
| [managed_backup.sp_backup_config_advanced](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-advanced-transact-sql) | Configures advanced settings for SQL Server managed backup to Microsoft Azure, such as encryption. |
| [managed_backup.sp_backup_config_schedule](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-config-schedule-transact-sql) | Creates a custom schedule for SQL Server managed backup to Microsoft Azure. |
| [managed_backup.sp_ backup_master_switch](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-master-switch-transact-sql) | Pauses and resumes SQL Server managed backup to Microsoft Azure. |
| [managed_backup.sp_set_parameter](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-set-parameter-transact-sql) | Enables and configures monitoring for SQL Server managed backup to Microsoft Azure. Examples: enabling extended events, mail settings for notifications. |
| [managed_backup.sp_backup_on_demand](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-backup-on-demand-transact-sql) | Performs an ad hoc backup for a database that is enabled to use SQL Server managed backup to Microsoft Azure without breaking the log chain. |
| [managed_backup.fn_backup_db_config](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/managed-backup-fn-backup-db-config-transact-sql) | Returns the current SQL Server managed backup to Microsoft Azure status and configuration values for a database, or for all the databases on the instance. |
| [managed_backup.fn_is_master_switch_on](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/managed-backup-fn-is-master-switch-on-transact-sql) | Returns the status of the master switch. |
| [managed_backup.sp_get_backup_diagnostics](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/managed-backup-sp-get-backup-diagnostics-transact-sql) | Returns the events logged by Extended Events. |
| [managed_backup.fn_get_parameter](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/managed-backup-fn-get-parameter-transact-sql) | Returns the current values for backup system settings such as monitoring and mail settings for alerts. |
| [managed_backup.fn_available_backups](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/managed-backup-fn-available-backups-transact-sql) | Retrieves available backups for a specified database or for all the databases in an instance. |
| [managed_backup.fn_get_current_xevent_settings](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/managed-backup-fn-get-current-xevent-settings-transact-sql) | Returns the current extended event settings. |
| [managed_backup.fn_get_health_status](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/managed-backup-fn-get-health-status-transact-sql) | Returns the aggregated counts of errors logged by Extended Events for a specified period. |
