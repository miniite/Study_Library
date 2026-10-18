---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/thread_and_task_architecture_guide/11_Best_practices_for_running_SQL_Ser"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Thread and task architecture guide - Best practices for running SQL Server on computers that have more than 64 CPUs

[← Hot add CPU](<10_Hot_add_CPU.md>) · [overview ↑](<_index.md>) · section 11/11 of [Thread and task architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn about thread and task architecture in SQL Server, including task scheduling, and the best practices for using computers with more than 64 CPUs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/thread-and-task-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Assignment of hardware threads to CPUs

Don't use the affinity mask and affinity64 mask server configuration options to bind processors to specific threads. These options are limited to 64 CPUs. Use the `SET PROCESS AFFINITY` option of [ALTER SERVER CONFIGURATION](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-server-configuration-transact-sql) instead.

### Transaction log file size management

Don't rely on autogrow to increase the size of the transaction log file. Increasing the transaction log must be a serial process. Extending the log can prevent transaction write operations from proceeding until the log extension is finished. Instead, preallocate space for the log files by setting the file size to a value large enough to support the typical workload in the environment.

### Set max degree of parallelism for index operations

The performance of index operations such as creating or rebuilding indexes can be improved on computers that have many CPUs by temporarily setting the recovery model of the database to either the bulk-logged or simple recovery model. These index operations can generate significant log activity and log contention can affect the best degree of parallelism (DOP) choice made by SQL Server.

In addition to adjusting the **max degree of parallelism (MAXDOP)** server configuration option, consider adjusting the parallelism for index operations using the [MAXDOP option](<../../../02_Indexing/Index_DDL_Reference/alter_index_transact_sql/_index.md>). For more information, see [Configure Parallel Index Operations](<../../../02_Indexing/Index_Maintenance/configure_parallel_index_operations.md>). For more information and guidelines about adjusting the max degree of parallelism server configuration option, see [Configure the max degree of parallelism server configuration option](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option).

### Maximum number of worker threads option

SQL Server dynamically configures the **max worker threads** server configuration option at startup. SQL Server uses the number of available CPUs and the system architecture to determine this server configuration during startup, using a documented [formula](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-worker-threads-server-configuration-option#recommendations).

This option is an advanced option, and should be changed only by an experienced database professional.

If you suspect that there is a performance problem, it is probably not the availability of worker threads. The cause is more likely something like I/O that is causing the worker threads to wait. It is best to find the root cause of a performance issue before you change the max worker threads setting. However, if you need to manually set the maximum number of worker threads, this configuration value must always be set to a value of at least seven times the number of CPUs that are present on the system. For more information, see [Configure the max worker threads](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-the-max-worker-threads-server-configuration-option).

### Avoid the use of SQL Trace and SQL Server Profiler

We recommend that you don't use SQL Trace and SQL Profiler in a production environment. The overhead for running these tools also increases as the number of CPUs increases. If you must use SQL Trace in a production environment, limit the number of trace events to a minimum. Carefully profile and test each trace event under load, and avoid using combinations of events that significantly affect performance.

> **Important**
> SQL Trace and SQL Server Profiler are deprecated. The *Microsoft.SqlServer.Management.Trace* namespace that contains the SQL Server Trace and Replay objects are also deprecated.  
> This feature will be removed in a future version of SQL Server. Avoid using this feature in new development work, and plan to modify applications that currently use this feature.  
> Use Extended Events instead. For more information on [Extended Events](<../../../07_Monitoring_and_Troubleshooting/Extended_Events/extended_events/_index.md>), see [Quick Start: Extended events in SQL Server](<../../../07_Monitoring_and_Troubleshooting/Extended_Events/quick_start_extended_events_in_sql_server/_index.md>) and [SSMS XEvent Profiler](<../../../07_Monitoring_and_Troubleshooting/Extended_Events/use_the_ssms_xe_profiler.md>).

> **Note**
> SQL Server Profiler for Analysis Services workloads is NOT deprecated, and will continue to be supported.

### Set the number of `tempdb` data files

The number of files depends on the number of (logical) processors on the machine. As a general rule, if the number of logical processors is less than or equal to eight, use the same number of data files as logical processors. If the number of logical processors is greater than eight, use eight data files and then if contention continues, increase the number of data files by multiples of 4 until the contention is reduced to acceptable levels or make changes to the workload/code. Also keep in mind other recommendations for `tempdb`, available in [Optimizing tempdb performance in SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/databases/tempdb-database#optimizing-tempdb-performance-in-sql-server).

However, by carefully considering the concurrency needs of `tempdb`, you can reduce database management overhead. For example, if a system has 64 CPUs and usually only 32 queries use `tempdb`, increasing the number of `tempdb` files to 64 will not improve performance.

### SQL Server components that can use more than 64 CPUs

The following table lists SQL Server components and indicates whether they can use more that 64 CPUs.

| Process name | Executable program | Use more than 64 CPUs |
| --- | --- | --- |
| SQL Server Database Engine | Sqlserver.exe | Yes |
| Reporting Services | Rs.exe | No |
| Analysis Services | As.exe | No |
| Integration Services | Is.exe | No |
| Service Broker | Sb.exe | No |
| Full-Text Search | Fts.exe | No |
| SQL Server Agent | Sqlagent.exe | No |
| SQL Server Management Studio | Ssms.exe | No |
| SQL Server Setup | Setup.exe | No |
