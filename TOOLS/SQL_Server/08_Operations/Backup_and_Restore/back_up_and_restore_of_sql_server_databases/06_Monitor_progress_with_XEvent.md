---
id: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore/back_up_and_restore_of_sql_server_databases/06_Monitor_progress_with_XEvent"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Backup_and_Restore"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Back up and restore SQL Server databases - Monitor progress with XEvent

[← Security risk of restoring backups from untrusted sources](<05_Security_risk_of_restoring_backups.md>) · [Work with backup devices and backup media →](<07_Work_with_backup_devices_and_backu.md>) · section 6/11 of [Back up and restore SQL Server databases](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - This article describes the benefits of backing up SQL Server databases and introduces backup and restore strategies and security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Backup and restore operations can take a long time because of the size of a database and the complexity of the operations involved. When issues arise with either operation, use the `backup_restore_progress_trace` extended event to monitor progress live. For more information about extended events, see [Extended Events overview](<../../../07_Monitoring_and_Troubleshooting/Extended_Events/extended_events/_index.md>).

  > **Warning**
  > The `backup_restore_progress_trace` extended event can cause performance issues and consume a large amount of disk space. Use it for short periods, exercise caution, and test thoroughly before using it in production.

```sql
-- Create the backup_restore_progress_trace extended event session
CREATE EVENT SESSION [BackupRestoreTrace] ON SERVER
ADD EVENT sqlserver.backup_restore_progress_trace
ADD TARGET package0.event_file (SET filename = N'BackupRestoreTrace')
WITH
(
    MAX_MEMORY = 4096 KB,
    EVENT_RETENTION_MODE = ALLOW_SINGLE_EVENT_LOSS,
    MAX_DISPATCH_LATENCY = 5 SECONDS,
    MAX_EVENT_SIZE = 0 KB,
    MEMORY_PARTITION_MODE = NONE,
    TRACK_CAUSALITY = OFF,
    STARTUP_STATE = OFF
);
GO

-- Start the event session
ALTER EVENT SESSION [BackupRestoreTrace] ON SERVER
STATE = START;
GO

-- Stop the event session
ALTER EVENT SESSION [BackupRestoreTrace] ON SERVER
STATE = STOP;
GO
```

### Sample output from Extended Event

![Screenshot of an example of back up xevent output.](<../../../_media/backup_xevent_example_85ee8e.png>)

![Screenshot of an example of back up xevent output, continued.](<../../../_media/restore_xevent_example_7a8c94.png>)

## More about backup tasks

- [Create a maintenance plan](https://learn.microsoft.com/en-us/sql/relational-databases/maintenance-plans/create-a-maintenance-plan)
- [Create a SQL Server Agent job in SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/agent/create-a-job)
- [Configure schedule for SQL Server Agent job](https://learn.microsoft.com/en-us/ssms/agent/schedule-a-job)

<a id="working-with-backup-devices-and-backup-media"></a>
