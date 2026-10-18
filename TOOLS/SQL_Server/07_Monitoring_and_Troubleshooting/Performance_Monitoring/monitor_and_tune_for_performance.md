---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring/monitor_and_tune_for_performance"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-and-tune-for-performance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and Tune for Performance

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-and-tune-for-performance)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about monitoring databases to assess server performance, using periodic snapshots and gathering data continuously to track performance trends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-and-tune-for-performance](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-and-tune-for-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The goal of monitoring databases is to assess how a server is performing. Effective monitoring involves taking periodic snapshots of current performance to isolate processes that are causing problems, and gathering data continuously over time to track performance trends.

Ongoing evaluation of the database performance helps you minimize response times and maximize throughput, yielding optimal performance. Efficient network traffic, disk I/O, and CPU usage are key to peak performance. You need to thoroughly analyze the application requirements, understand the logical and physical structure of the data, assess database usage, and negotiate tradeoffs between conflicting uses such as online transaction processing (OLTP) versus decision support.

<a id="monitoring-and-tuning-databases-for-performance"></a>

## Monitor and tuning databases for performance

Microsoft SQL Server and the Microsoft Windows operating system provide utilities to view the current condition of the database and track performance as conditions change. There are a variety of tools and techniques you can use to monitor Microsoft SQL Server. Monitoring SQL Server helps you:

- Determine whether you can improve performance. For example, by monitoring the response times for frequently used queries, you can determine whether changes to the query or indexes on the tables are required.

- Evaluate user activity. For example, by monitoring users trying to connect to an instance of SQL Server, you can determine whether security is set up adequately and test applications or development systems. For example, by monitoring SQL queries as they are executed, you can determine whether they are written correctly and producing the expected results.

- Troubleshoot problems or debug application components, such as stored procedures.

<a id="monitoring-in-a-dynamic-environment"></a>

## Monitor in a dynamic environment

Changing conditions result in changing performance. In your evaluations, you can see performance changes as the number of users increases, user access and connection methods change, database contents grow, client applications change, data in the applications changes, queries become more complex, and network traffic rises. Using tools to monitor performance helps you associate changes in performance with changing conditions and complex queries. **Examples:**

- By monitoring the response times for frequently used queries, you can determine whether changes to the query or indexes on the tables where the queries execute are required.

- By monitoring Transact-SQL queries as they are executed, you can determine whether the queries are written correctly and producing the expected results.

- By monitoring users that try to connect to an instance of SQL Server, you can determine whether security is set up adequately and test applications or development systems.

Response time is the length of time required for the first row of the result set to be returned to the user in the form of visual confirmation that a query is being processed. Throughput is the total number of queries handled by the server during a specified period of time.

As the number of users increases, so does the competition for a server's resources, which in turn increases response time and decreases overall throughput.

<a id="monitoring-and-performance-tuning-tasks"></a>

## Monitor and performance tuning tasks

| Topic | Task |
| --- | --- |
| [Monitor SQL Server Components](<monitor_sql_server_components/_index.md>) | Required steps to monitor any SQL Server component, such as Activity Monitor, Extended Events, and Dynamic Management Views and Functions, etc. |
| [Performance monitoring and tuning tools](<performance_monitoring_and_tuning_tools/_index.md>) | Lists the monitoring and tuning tools available with SQL Server, such as Live Query Statistics, and the Database Engine Tuning Advisor. |
| [Upgrade databases using the Query Tuning Assistant](<../../04_Query_Processing/Tuning_Methodology/upgrade_dbcompat_using_qta/_index.md>) | Keep workload performance stability during the upgrade to newer database compatibility level. |
| [Monitor performance by using the Query Store](<../../04_Query_Processing/Query_Store/monitoring_performance_by_using_the_query_sto/_index.md>) | Use Query Store to automatically capture a history of queries, plans, and runtime statistics, and retain these for your review. |
| [Establish a Performance Baseline](<../../04_Query_Processing/Tuning_Methodology/establish_a_performance_baseline.md>) | How to establish a performance baseline. |
| [Isolate Performance Problems](<../../04_Query_Processing/Tuning_Methodology/isolate_performance_problems.md>) | Isolate database performance problems. |
| [Identify Bottlenecks](<../../04_Query_Processing/Tuning_Methodology/identify_bottlenecks.md>) | Monitor and track server performance to identify bottlenecks. |
| [Use DMVs to Determine Usage Statistics and Performance of Views](<../Dynamic_Management_Views/use_dmvs_determine_usage_performance_views.md>) | Covers methodology and scripts used to get information about the performance of queries. |
| [Server Performance and Activity Monitoring](<server_performance_and_activity_monitoring/_index.md>) | Use SQL Server and Windows performance and activity monitoring tools. |
| [Monitor Resource Usage (Performance Monitor)](https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/monitor-resource-usage-system-monitor) | Using System Monitor (also known as perfmon) to measure the performance of SQL Server using performance counters. |

## Related content

- [Automated Administration Across an Enterprise](https://learn.microsoft.com/en-us/ssms/agent/automated-administration-across-an-enterprise)
- [Compare and Analyze Execution Plans](<../../04_Query_Processing/Execution_Plans/compare_and_analyze_execution_plans.md>)
- [Display and save execution plans](<../../04_Query_Processing/Execution_Plans/display_and_save_execution_plans.md>)
