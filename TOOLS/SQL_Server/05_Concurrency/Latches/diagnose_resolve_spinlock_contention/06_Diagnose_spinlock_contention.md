---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_spinlock_contention/06_Diagnose_spinlock_contention"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-spinlock-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve spinlock contention on SQL Server - Diagnose spinlock contention

[← Examples](<05_Examples.md>) · [Diagnostic walkthrough →](<07_Diagnostic_walkthrough.md>) · section 6/10 of [Diagnose and resolve spinlock contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - This article is an in-depth look at diagnosing and resolving spinlock contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-spinlock-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-spinlock-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides information for diagnosing SQL Server spinlock contention. The primary tools used to diagnose spinlock contention are:

| Tool | Use |
| --- | --- |
| **Performance Monitor** | Look for high CPU conditions or divergence between throughput and CPU consumption. |
| **Spinlock statistics** | Query the [sys.dm_os_spinlock_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-spinlock-stats-transact-sql) DMV to look for a high number of spins and backoff events over periods of time. |
| **Wait statistics** | Starting with SQL Server 2025 (17.x), query the [sys.dm_os_wait_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-wait-stats-transact-sql) and [sys.dm_exec_session_wait_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-exec-session-wait-stats-transact-sql) DMVs using the `SPINLOCK_EXT` wait type. Requires [trace flag 8134](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql#tf8134). For more information, see [SPINLOCK_EXT](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-wait-stats-transact-sql#spinlock_ext). |
| **SQL Server extended events** | Used to track call stacks for spinlocks that are experiencing a high number of spins. |
| **Memory dumps** | In some cases, memory dumps of the SQL Server process and the Windows Debugging tools. In general, this level of analysis is done when the Microsoft Support teams are engaged. |

The general technical process for diagnosing SQL Server Spinlock contention is:

1. **Step 1**: Determine that there's contention that might be spinlock related.

1. **Step 2**: Capture statistics from `sys.dm_os_spinlock_stats` to find the spinlock type experiencing the most contention.

1. **Step 3**: Obtain debug symbols for sqlservr.exe (sqlservr.pdb) and place the symbols in the same directory as the SQL Server service .exe file (sqlservr.exe) for the instance of SQL Server.\ In order to see the call stacks for the backoff events, you must have symbols for the particular version of SQL Server that you're running. Symbols for SQL Server are available on the Microsoft Symbol Server. For more information about how to download symbols from the Microsoft Symbol Server, see [Debugging with symbols](https://learn.microsoft.com/en-us/windows/win32/dxtecharts/debugging-with-symbols).

1. **Step 4**: Use SQL Server Extended Events to trace the backoff events for the spinlock types of interest. The events to capture are `spinlock_backoff` and `spinlock_backoff_warning`.

Extended Events provide the ability to track the backoff events and capture the call stack for those operation(s) most prevalently trying to obtain the spinlock. By analyzing the call stack, it's possible to determine what type of operation is contributing to contention for any particular spinlock.
