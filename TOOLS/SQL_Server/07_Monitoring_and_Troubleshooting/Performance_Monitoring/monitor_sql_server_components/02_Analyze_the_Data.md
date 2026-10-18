---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring/monitor_sql_server_components/02_Analyze_the_Data"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-sql-server-components"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor SQL Server Components - Analyze the Data

[← Determine Your Monitoring Goals + Select the Appropriate Tool](<01_Determine_Your_Monitoring_Goals_Se.md>) · [overview ↑](<_index.md>) · section 2/2 of [Monitor SQL Server Components](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how monitoring lets you identify performance trends. SQL Server provides a service in a dynamic environment, so changes may be necessary over time.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-sql-server-components](https://learn.microsoft.com/en-us/sql/relational-databases/performance/monitor-sql-server-components); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After the trace has finished, analyze the data to see if you have achieved your monitoring goal. If you haven't, modify the components or metrics that you used to monitor the server.

The following outlines the process for capturing event data and putting it to use.

1. Apply filters to limit the event data collected.

    Limiting the event data allows for the system to focus on the events pertinent to the monitoring scenario. For example, if you want to monitor slow queries, you can use a filter to monitor only those queries issued by the application that take more than 30 seconds to run against a particular database.

    For more information on filtering Extended Event traces, see [Quickstart: Extended Events](<../../Extended_Events/quick_start_extended_events_in_sql_server/_index.md>).

    For more information on filtering SQL Trace, see [Set a Trace Filter (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/set-a-trace-filter-transact-sql) and [Filter Events in a Trace (SQL Server Profiler)](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/filter-events-in-a-trace-sql-server-profiler).

1. Monitor (capture) events.

    As soon as it's enabled, active monitoring captures data from the specified application, instance of SQL Server, or operating system. For example, when disk activity is monitored using System Monitor, monitoring captures event data, such as disk reads and writes, and displays it on the screen. For more information, see [Monitor Resource Usage (Performance Monitor)](https://learn.microsoft.com/en-us/sql/relational-databases/performance-monitor/monitor-resource-usage-system-monitor).

1. Save captured event data.

    Saving captured event data lets you analyze it later. Captured event data that is saved to a file that can be loaded back into the tool that originally created it for analysis. Saving captured event data is important when you're creating a performance baseline. The performance baseline data is saved and used, when comparing recently captured event data, to determine whether performance is optimal.

    Extended Events permits event data to be saved to an event file, event counter, histogram, and ring buffer. For more information, see [Targets for Extended Events](<../../Extended_Events/targets_for_extended_events_in_sql_server/_index.md>).

    SQL Trace event data can even be replayed using the Distributed Replay Utility or SQL Server Profiler. SQL Server Profiler permits event data to be saved to a file or SQL Server table. For more information, see [SQL Server Profiler Templates and Permissions](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/sql-server-profiler-templates-and-permissions).

1. Create trace templates that contain the settings specified to capture the events.

    Trace templates include specifications about the events themselves, event data, and filters that are used to capture data. These templates can be used to monitor a specific set of events later without redefining the events, event data, and filters. For example, if you want to frequently monitor the number of deadlocks, and the users involved in those deadlocks, you can create a template defining those events, event data, and event filters; save the template; and reapply the filter the next time that you want to monitor deadlocks.

    An Extended Event session definition is a template that can be scripted and re-used. To create and manage sessions, see [Manage Event Sessions in the Object Explorer](<../../Extended_Events/manage_event_sessions_in_the_object_explorer.md>). The Management Studio XEvent Profiler already provides templates that are ready to use. For more information, see [Use the SSMS XEvent Profiler](<../../Extended_Events/use_the_ssms_xe_profiler.md>).

    SQL Server Profiler uses trace templates for this purpose. For more information, see [Set Trace Definition Defaults (SQL Server Profiler)](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/set-trace-definition-defaults-sql-server-profiler) and [Create a Trace Template (SQL Server Profiler)](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/create-a-trace-template-sql-server-profiler).

    > **Tip**
    > A SQL Trace definition can be converted to an Extended Event session. For more information, see [Convert an Existing SQL Trace Script to an Extended Events Session](<../../Extended_Events/convert_an_existing_sql_trace_script_to_an_ex/_index.md>).

1. Analyze captured event data.

     To be analyzed, the captured event data is loaded into the application that captured the data.

     For example, a captured Extended Event trace can be reloaded into SQL Server Management Studio for viewing and analysis. For more information, see [View event data in SQL Server Management Studio](<../../Extended_Events/advanced_viewing_of_target_data_from_extended/_index.md>).

     SQL Trace data can be reloaded into SQL Server Profiler for viewing and analysis. For more information, see [View and Analyze Traces with SQL Server Profiler](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/view-and-analyze-traces-with-sql-server-profiler).

     Analyzing event data involves determining what is occurring and why. This information lets you make changes that can improve performance, such as adding more memory, changing indexes, correcting coding problems with Transact-SQL statements or stored procedures, and so on, depending on the type of analysis performed. For example, you can use the Database Engine Tuning Advisor to analyze a captured trace from Extended Events or SQL Server Profiler and make index recommendations based on the results.

1. Replay captured event data (optional).

     Event replay lets you establish a test copy of the database environment from which the data was captured, and then repeat the captured events as they occurred originally on the real system. This capability is only available with the Distributed Replay Utility or SQL Server Profiler. You can replay the events at the same speed as they originally occurred, as fast as possible (to stress the system), or more likely, one step at a time (to analyze the system after each event has occurred). By analyzing the exact events in a test environment, you can prevent harm to the production system. For more information, see [Replay Traces](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/replay-traces).
