---
id: "TOOLS/SQL_Server/05_Concurrency/Latches/diagnose_resolve_latch_contention/08_Diagnose_SQL_Server_latch_contenti"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Latches"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Diagnose and resolve latch contention on SQL Server - Diagnose SQL Server latch contention

[← Factors affecting latch contention](<07_Factors_affecting_latch_contention.md>) · [Analyze current wait buffer latches →](<09_Analyze_current_wait_buffer_latche.md>) · section 8/16 of [Diagnose and resolve latch contention on SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/16)** - This article is an in-depth look at diagnosing and resolving latch contention in SQL Server. This article was originally published by the SQLCAT team at Microsoft.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention](https://learn.microsoft.com/en-us/sql/relational-databases/diagnose-resolve-latch-contention); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides information for diagnosing SQL Server latch contention to determine if it's problematic to your environment.

### Tools and methods for diagnosing latch contention

The primary tools used to diagnose latch contention are:

- Performance Monitor to monitor CPU utilization and wait times within SQL Server and establish whether there's a relationship between CPU utilization and latch wait times.

- The SQL Server DMVs, which can be used to determine the specific type of latch that is causing the issue and the affected resource.

- In some cases memory dumps of the SQL Server process must be obtained and analyzed with Windows debugging tools.

> **Note**
> This level of advanced troubleshooting is typically only required if troubleshooting non-buffer latch contention. You might wish to engage Microsoft Product Support Services for this type of advanced troubleshooting.

The technical process for diagnosing latch contention can be summarized in the following steps:

1. Determine that there's contention that might be latch-related.

1. Use the DMV views provided in [Appendix: SQL Server Latch Contention Scripts](#appendix-sql-server-latch-contention-scripts) to determine the type of latch and resources affected.

1. Alleviate the contention using one of the techniques described in [Handling Latch Contention for Different Table Patterns](#handling-latch-contention-for-different-table-patterns).

### Indicators of latch contention

As stated previously, latch contention is only problematic when the contention and wait time associated with acquiring page latches prevents throughput from increasing when CPU resources are available. Determining an acceptable amount of contention requires a holistic approach that considers performance and throughput requirements together with available I/O and CPU resources. This section walks you through determining the impact of latch contention on workload as follows:

1. Measure overall wait times during a representative test.
1. Rank them in order.
1. Determine the proportion of wait times that are related to latches.

Cumulative wait information is available from the `sys.dm_os_wait_stats` DMV. The most common type of latch contention is buffer latch contention, observed as an increase in wait times for latches with a `wait_type` of `PAGELATCH_*`. Non-buffer latches are grouped under the `LATCH*` wait type. As the following diagram illustrates, you should first take a cumulative look at system waits using the `sys.dm_os_wait_stats` DMV to determine the percentage of the overall wait time caused by buffer or non-buffer latches. If you encounter non-buffer latches, the `sys.dm_os_latch_stats` DMV must also be examined.

The following diagram describes the relationship between the information returned by the `sys.dm_os_wait_stats` and `sys.dm_os_latch_stats` DMVs.

![Diagram of latch waits.](<../../../_media/image7_99493d.png>)

For more information about the `sys.dm_os_wait_stats` DMV, see [sys.dm_os_wait_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-wait-stats-transact-sql) in SQL Server help.

For more information about the `sys.dm_os_latch_stats` DMV, see [sys.dm_os_latch_stats](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-latch-stats-transact-sql) in SQL Server help.

The following measures of latch wait time are indicators that excessive latch contention is affecting application performance:

- **Average page latch wait time consistently increases with throughput**: If average page latch wait times consistently increase with throughput and if average buffer latch wait times also increase above expected disk response times, you should examine current waiting tasks using the `sys.dm_os_waiting_tasks` DMV. Averages can be misleading if analyzed in isolation so it's important to look at the system live when possible to understand workload characteristics. In particular, check whether there are high waits on `PAGELATCH_EX` and/or `PAGELATCH_SH` requests on any pages. Follow these steps to diagnose increasing average page latch wait times with throughput:

  - Use the sample scripts [Query sys.dm_os_waiting_tasks Ordered by Session ID](#waiting-tasks-script1) or [Calculate Waits Over a Time Period](#calculate-waits-over-a-time-period) to look at current waiting tasks and measure average latch wait time.

  - Use the sample script [Query Buffer Descriptors to Determine Objects Causing Latch Contention](#query-buffer-descriptors) to determine the index and underlying table on which the contention is occurring.

  - Measure average page latch wait time with the Performance Monitor counter **MSSQL%InstanceName%\\Wait Statistics\\Page Latch Waits\\Average Wait Time** or by running the `sys.dm_os_wait_stats` DMV.

  > **Note**
  > To calculate the average wait time for a particular wait type (returned by `sys.dm_os_wait_stats` as `wt_:type`), divide total wait time (returned as `wait_time_ms`) by the number of waiting tasks (returned as `waiting_tasks_count`).

- **Percentage of total wait time spent on latch wait types during peak load**: If the average latch wait time as a percentage of overall wait time increases in line with application load, then latch contention might be affecting performance and should be investigated.

  Measure page latch waits and non-page latch waits with the [SQL Server, Wait Statistics object](https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/sql-server-wait-statistics-object) performance counters. Then compare the values for these performance counters to performance counters associated with CPU, I/O, memory, and network throughput. For example, transactions/sec and batch requests/sec are two good measures of resource utilization.

  > **Note**
  > Relative wait time for each wait type isn't included in the `sys.dm_os_wait_stats` DMV because this DMW measures wait times since the last time that the instance of SQL Server was started or the cumulative wait statistics were reset using `DBCC SQLPERF`. To calculate the relative wait time for each wait type take a snapshot of `sys.dm_os_wait_stats` before peak load, after peak load, and then calculate the difference. The sample script [Calculate Waits Over a Time Period](#calculate-waits-over-a-time-period) can be used for this purpose.

  For a **non-production environment** only, clear the `sys.dm_os_wait_stats` DMV with the following command:

  ```sql
  DBCC SQLPERF ('sys.dm_os_wait_stats', 'CLEAR');
  ```

  A similar command can be run to clear the `sys.dm_os_latch_stats` DMV:

  ```sql
  DBCC SQLPERF ('sys.dm_os_latch_stats', 'CLEAR');
  ```

- **Throughput doesn't increase, and in some case decreases, as application load increases and the number of CPUs available to SQL Server increases**: This was illustrated in [Example of Latch Contention](#example-of-latch-contention).

- **CPU Utilization doesn't increase as application workload increases**: If the CPU utilization on the system doesn't increase as concurrency driven by application throughput increases, this is an indicator that SQL Server is waiting on something and symptomatic of latch contention.

Analyze root cause. Even if each of the preceding conditions is true it's still possible that the root cause of the performance issues lies elsewhere. In fact, in most cases suboptimal CPU utilization is caused by other types of waits such as blocking on locks, I/O related waits or network-related issues. As a rule of thumb it's always best to resolve the resource wait that represents the greatest proportion of overall wait time before proceeding with more in-depth analysis.

<a id="analyzing-current-wait-buffer-latches"></a>
