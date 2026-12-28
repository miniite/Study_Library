# D2-B. Performance and concurrency in detail

[Index](00_Index.md) · [← Security](03_D2_Security.md) · [Next: CI/CD, DAB, monitoring →](05_D2_CICD_DAB_Change_Monitoring.md) · [Short notes](../SHORT_NOTES/03_Domain2_Secure_Optimize_Deploy.md)

---

## 1. Database configuration

> 📂 **SQL / T-SQL notes:** [Row versioning](../../../../TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/_index.md) · [Optimized locking](../../../../TOOLS/SQL_Server/05_Concurrency/Optimized_Locking/_index.md) · [Intelligent query processing](../../../../TOOLS/SQL_Server/04_Query_Processing/Intelligent_Query_Processing/_index.md)

| Setting | Controls | Note |
|---|---|---|
| Compatibility level | optimizer and language behaviour | 170 = SQL Server 2025; raise with Query Store on |
| `MAXDOP` (database scoped) | cores per query | lower for busy OLTP |
| `READ_COMMITTED_SNAPSHOT` | row versioning for read committed | on by default in Azure SQL Database |
| `ALLOW_SNAPSHOT_ISOLATION` | permits `SNAPSHOT` | still set per session |
| `OPTIMIZED_LOCKING` | fewer, shorter locks | relies on accelerated database recovery |
| `PREVIEW_FEATURES` | preview engine features | SQL Server 2025 |

```sql
ALTER DATABASE SCOPED CONFIGURATION SET MAXDOP = 4;
ALTER DATABASE CURRENT SET COMPATIBILITY_LEVEL = 170;
ALTER DATABASE CURRENT SET QUERY_STORE = ON (OPERATION_MODE = READ_WRITE);
```

Intelligent query processing (by compatibility level): memory grant feedback, adaptive joins, interleaved execution for multi-statement TVFs, table variable deferred compilation, scalar UDF inlining, parameter sensitive plan optimization.

---

## 2. Query Store

> 📂 **SQL / T-SQL notes:** [Query Store](../../../../TOOLS/SQL_Server/04_Query_Processing/Query_Store/_index.md) · [Automatic tuning](../../../../TOOLS/SQL_Server/04_Query_Processing/Automatic_Tuning/_index.md)

```
captures: query text → plans → runtime stats and waits over time
use it:   regressed queries → compare plans → force plan or add hint
```

```sql
EXEC sys.sp_query_store_force_plan   @query_id = 42, @plan_id = 7;
EXEC sys.sp_query_store_set_hints    @query_id = 42, @query_hints = N'OPTION (MAXDOP 1)';  -- no code change
```

| Problem | Fix |
|---|---|
| Query Store went read-only | raise `MAX_STORAGE_SIZE_MB`, size-based cleanup `AUTO` |
| Slower after compatibility upgrade | find regression, force the old plan (do not roll back the level first) |
| Cannot edit the application's query | Query Store hint |

---

## 3. Reading execution plans

> 📂 **SQL / T-SQL notes:** [Seeks, scans, lookups](../../../../TOOLS/SQL_Server/04_Query_Processing/Execution_Plans/Seeks_Scans_and_Lookups/_index.md) · [Reading execution plans](../../../../01_Databases_and_SQL/Query_Performance/Execution_Plans/Reading_Execution_Plans.md)  
> 🧭 **Code and when to use / skip:** [Index walkthrough](09_Index_Walkthrough.md)

| You see | Means | Do |
|---|---|---|
| Key lookup | index lacks some selected columns | `INCLUDE` them |
| Scan where few rows expected | no usable index or not sargable | index or rewrite |
| Implicit conversion warning | parameter type differs from column | match the types |
| Estimated far from actual | stale statistics or table variable | update statistics |
| Sort or hash spill | memory grant too small | better estimates, index for order |
| Missing index hint | suggestion only | check against existing indexes |

Estimated plan does not run the query; actual plan does and includes runtime rows.

---

## 4. DMVs to know

> 📂 **SQL / T-SQL notes:** [DMVs](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Dynamic_Management_Views/_index.md) · [Wait statistics](../../../../TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Wait_Statistics/_index.md) · [Index DMVs](../../../../TOOLS/SQL_Server/02_Indexing/Index_Analysis_DMVs/_index.md)

| View | Shows |
|---|---|
| `sys.dm_exec_requests` | running requests, waits, blocker |
| `sys.dm_exec_sessions` | connections, including sleeping ones |
| `sys.dm_tran_locks` | locks held and requested |
| `sys.dm_exec_query_stats` | totals for cached plans |
| `sys.dm_os_wait_stats` | server waits |
| `sys.dm_db_wait_stats` | database waits (Azure SQL Database) |
| `sys.dm_db_resource_stats` | CPU, IO, memory percent, about last hour |
| `sys.dm_db_missing_index_details` | index suggestions |
| `sys.dm_db_index_physical_stats` | fragmentation |

```sql
SELECT r.session_id, r.blocking_session_id, r.wait_type, r.wait_time, t.text
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.blocking_session_id <> 0;
```

| Wait | Usually |
|---|---|
| `LCK_M_*` | blocking |
| `PAGEIOLATCH_*` | reading pages from disk |
| `PAGELATCH_*` | in-memory page contention |
| `WRITELOG` | log write speed |
| `CXPACKET` / `CXCONSUMER` | parallelism |

---

## 5. Concurrency

> 📂 **SQL / T-SQL notes:** [Blocking](../../../../TOOLS/SQL_Server/05_Concurrency/Blocking_Analysis/_index.md) · [Deadlocks](../../../../TOOLS/SQL_Server/05_Concurrency/Deadlocks/_index.md) · [Isolation and row versioning](../../../../TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/_index.md) · [Lock escalation](../../../../TOOLS/SQL_Server/05_Concurrency/Lock_Escalation/_index.md) · [Optimistic concurrency](../../../../01_Databases_and_SQL/Transactions_and_Concurrency/ACID_Transactions/Lock_Holding_and_Optimistic_Concurrency.md)

```
Pessimistic: lock first            Optimistic: check on write
└── UPDLOCK, HOLDLOCK             └── rowversion, SNAPSHOT
```

```sql
UPDATE dbo.Product SET Price = @p
WHERE ProductID = @id AND RowVer = @oldRowVer;
IF @@ROWCOUNT = 0 THROW 50001, 'Row changed by someone else.', 1;
```

| Hint | Effect |
|---|---|
| `NOLOCK` | dirty reads, may skip or repeat rows |
| `UPDLOCK` | take update lock on read, avoids conversion deadlock |
| `HOLDLOCK` | serializable range |
| `READPAST` | skip locked rows (queue tables) |

| Error | Meaning |
|---|---|
| 1205 | deadlock victim: retry |
| 1222 | lock timeout (`SET LOCK_TIMEOUT`) |
| 3960 | snapshot update conflict: retry |

Deadlock detail: the deadlock graph from Extended Events (`system_health` on SQL Server; Azure SQL has `database_xml_deadlock_report`). Lock escalation starts around 5,000 locks on one object.

---

## 6. Azure view

> 📂 **SQL / T-SQL notes:** [Query Store](../../../../TOOLS/SQL_Server/04_Query_Processing/Query_Store/_index.md) · [Automatic tuning](../../../../TOOLS/SQL_Server/04_Query_Processing/Automatic_Tuning/_index.md)

| Tool | For |
|---|---|
| Query Performance Insight | top queries in the portal (needs Query Store) |
| Automatic tuning | force last good plan, create index, drop index |
| Database watcher / Azure Monitor | fleet metrics and history |
