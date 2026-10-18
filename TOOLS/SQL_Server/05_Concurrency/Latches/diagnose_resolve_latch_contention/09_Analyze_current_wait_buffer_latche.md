---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/09_Analyze_current_wait_buffer_latche"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - Analyze current wait buffer latches

[← Diagnose SQL Server latch contention](<08_Diagnose_SQL_Server_latch_contenti.md>) · [SQL Server latch contention scenarios →](<10_SQL_Server_latch_contention_scenar.md>) · section 9/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Buffer latch contention manifests as an increase in wait times for latches with a `wait_type` of either `PAGELATCH_*` or `PAGEIOLATCH_*` as displayed in the `sys.dm_os_wait_stats` DMV. To look at the system in real-time run the following query on a system to join the `sys.dm_os_wait_stats`, `sys.dm_exec_sessions` and `sys.dm_exec_requests` DMVs. The results can be used to determine the current wait type for sessions executing on the server.

```sql
SELECT wt.session_id,
       wt.wait_type,
       er.last_wait_type AS last_wait_type,
       wt.wait_duration_ms,
       wt.blocking_session_id,
       wt.blocking_exec_context_id,
       resource_description
FROM sys.dm_os_waiting_tasks AS wt
     INNER JOIN sys.dm_exec_sessions AS es
         ON wt.session_id = es.session_id
     INNER JOIN sys.dm_exec_requests AS er
         ON wt.session_id = er.session_id
WHERE es.is_user_process = 1
      AND wt.wait_type <> 'SLEEP_TASK'
ORDER BY wt.wait_duration_ms DESC;
```

![Screenshot of wait type for executing sessions.](<../../../_media/image8_8e8b74.png>)

The statistics exposed by this query are described as follows:

| Statistic | Description |
| --- | --- |
| `session_id` | ID of the session associated with the task. |
| `wait_type` | The type of wait that SQL Server has recorded in the engine, which is preventing a current request from being executed. |
| `last_wait_type` | If this request has previously been blocked, this column returns the type of the last wait. Isn't nullable. |
| `wait_duration_ms` | The total wait time in milliseconds spent waiting on this wait type since SQL Server instance was started or since cumulative wait statistics were reset. |
| `blocking_session_id` | ID of the session that is blocking the request. |
| `blocking_exec_context_id` | ID of the execution context associated with the task. |
| `resource_description` | The `resource_description` column lists the exact page being waited for in the format: `<database_id>:<file_id>:<page_id>` |

The following query returns information for all non-buffer latches:

```sql
SELECT * FROM sys.dm_os_latch_stats
WHERE latch_class <> 'BUFFER'
ORDER BY wait_time_ms DESC;
```

![Screenshot of query output.](<../../../_media/image9_a21222.png>)

The statistics exposed by this query are described as follows:

| Statistic | Description |
| --- | --- |
| `latch_class` | The type of latch that SQL Server has recorded in the engine, which is preventing a current request from being executed. |
| `waiting_requests_count` | Number of waits on latches in this class since SQL Server restarted. This counter is incremented at the start of a latch wait. |
| `wait_time_ms` | The total wait time in milliseconds spent waiting on this latch type. |
| `max_wait_time_ms` | Maximum time in milliseconds any request spent waiting on this latch type. |

The values returned by this DMV are cumulative since last time the database engine was restarted or the DMV was reset. Use the `sqlserver_start_time` column in [sys.dm_os_sys_info](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-sys-info-transact-sql) to find the last database engine startup time. On a system that has been running a long time this means some statistics such as `max_wait_time_ms` are rarely useful. The following command can be used to reset the wait statistics for this DMV:

```sql
DBCC SQLPERF ('sys.dm_os_latch_stats', CLEAR);
```
