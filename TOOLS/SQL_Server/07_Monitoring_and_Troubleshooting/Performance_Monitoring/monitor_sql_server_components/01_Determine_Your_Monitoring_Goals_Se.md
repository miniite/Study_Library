---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring/monitor_sql_server_components/01_Determine_Your_Monitoring_Goals_Se"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-sql-server-components"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor SQL Server Components - Determine Your Monitoring Goals + Select the Appropriate Tool

[← overview](<_index.md>) · [Analyze the Data →](<02_Analyze_the_Data.md>) · section 1/2 of [Monitor SQL Server Components](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how monitoring lets you identify performance trends. SQL Server provides a service in a dynamic environment, so changes may be necessary over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-sql-server-components](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-sql-server-components); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Determine Your Monitoring Goals

To monitor SQL Server effectively you should clearly identify your reason for monitoring. Reasons can include the following:

- Establish a baseline for performance.
- Identify performance changes over time.
- Diagnose specific performance problems.
- Identify components or processes to optimize.
- Compare the effect of different client applications on performance.
- Audit user activity.
- Test a server under different loads.
- Test database architecture.
- Test maintenance schedules.
- Test backup and restore plans.
- Determining when to modify your hardware configuration.

After determining why you're monitoring, you should select the appropriate tools for that type of monitoring. The Windows operating system and SQL Server provide a complete set of tools to monitor servers in transaction-intensive environments. These tools clearly reveal the condition of an instance of the SQL Server Database Engine or an instance of SQL Server Analysis Services.

Windows provides the following tools for monitoring applications that are running on a server:

- [Start Performance Monitor (Windows)](<../start_system_monitor_windows.md>), which lets you collect and view real-time data about activities such as memory, disk, and processor usage.
- Performance logs and alerts
- Task Manager

For more information about Windows Server or Windows tools, see the Windows documentation.

SQL Server provides the following tools for monitoring components of SQL Server:

- [Extended Events overview](<../../Extended_Events/extended_events/_index.md>)
- [SQL Trace](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/sql-trace)
- [SQL Server Profiler](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/sql-server-profiler)
- [SQL Server Distributed Replay](https://learn.microsoft.com/en-us/sql/tools/distributed-replay/sql-server-distributed-replay)
- [Activity Monitor](<../activity_monitor.md>)
- SQL Server Management Studio Graphical Showplan
- [System Stored procedures](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/system-stored-procedures-transact-sql)
- [Database Console Commands (DBCC)](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-transact-sql)
- [System dynamic management views](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/system-dynamic-management-objects)
- [What are the SQL database functions?](https://learn.microsoft.com/en-us/sql/t-sql/functions/functions)
- [Set trace flags with DBCC TRACEON](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-traceon-trace-flags-transact-sql)

> **Important**
> SQL Trace and SQL Server Profiler are deprecated. The *Microsoft.SqlServer.Management.Trace* namespace that contains the Microsoft SQL Server Trace and Replay objects are also deprecated.  
> This feature will be removed in a future version of SQL Server. Avoid using this feature in new development work, and plan to modify applications that currently use this feature.  
> Use Extended Events instead. For more information on [Extended Events overview](<../../Extended_Events/extended_events/_index.md>), see [Quickstart: Extended Events](<../../Extended_Events/quick_start_extended_events_in_sql_server/_index.md>) and [Use the SSMS XEvent Profiler](<../../Extended_Events/use_the_ssms_xe_profiler.md>).

> **Note**
> SQL Server Profiler for Analysis Services workloads is NOT deprecated, and will continue to be supported.

For more information about SQL Server monitoring tools, see [Performance Monitoring and Tuning Tools](<../performance_monitoring_and_tuning_tools/_index.md>).

## Identify the Components to Monitor

The third step to monitoring an instance of SQL Server is to identify the components that you monitor. For example, if you're using SQL Server Profiler to trace a server you can define the trace to collect data about specific events. You can also exclude events that don't apply to your situation.

## Select Metrics for Monitored Components

After identifying the components to monitor, determine the metrics for components you monitor. For example, after selecting the events to include in a trace, you can choose to include only specific data about the events. Limiting the trace to data that is relevant to the trace minimizes the system resources required to perform the tracing.

## Monitor the Server

To monitor the server, run the monitoring tool that you have configured to gather data. For example, after a trace is defined, you can run the trace to gather data about events raised in the server.
