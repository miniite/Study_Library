---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring/server_performance_and_activity_monitoring/02_To_perform_monitoring_tasks_with_S"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Performance_Monitoring"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/performance/server-performance-and-activity-monitoring"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Server Performance and Activity Monitoring - To perform monitoring tasks with SQL Trace and SQL Server Profiler

[← To perform monitoring tasks with Windows tools + To perform monitoring tasks with Extended Events](<01_To_perform_monitoring_tasks_with_W.md>) · [overview ↑](<_index.md>) · section 2/2 of [Server Performance and Activity Monitoring](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Use these resources to learn how to use SQL Server and Windows performance and activity monitoring tools to assess how a server is performing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/performance/server-performance-and-activity-monitoring](https://learn.microsoft.com/en-us/sql/relational-databases/performance/server-performance-and-activity-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

> **Important**
> The next sections describe methods of using SQL Trace and SQL Server Profiler.  
> SQL Trace and SQL Server Profiler are deprecated. The *Microsoft.SqlServer.Management.Trace* namespace that contains the Microsoft SQL Server Trace and Replay objects are also deprecated.   
> This feature will be removed in a future version of SQL Server. Avoid using this feature in new development work, and plan to modify applications that currently use this feature.  
> Use Extended Events instead. For more information on [Extended Events](<../../Extended_Events/extended_events/_index.md>), see [Quick Start: Extended events in SQL Server](<../../Extended_Events/quick_start_extended_events_in_sql_server/_index.md>) and [SSMS XEvent Profiler](<../../Extended_Events/use_the_ssms_xe_profiler.md>).

> **Note**
> SQL Server Profiler for Analysis Services workloads is NOT deprecated, and will continue to be supported.

### To perform monitoring tasks with SQL Trace by using Transact-SQL stored procedures  
  
-   [Create a Trace &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/create-a-trace-transact-sql)  
  
-   [Set a Trace Filter &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/set-a-trace-filter-transact-sql)  
  
-   [Modify an Existing Trace &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/modify-an-existing-trace-transact-sql)  
  
-   [View a Saved Trace &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/view-a-saved-trace-transact-sql)  
  
-   [View Filter Information &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/view-filter-information-transact-sql)  
  
-   [Delete a Trace &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/delete-a-trace-transact-sql)  
  
### To create and modify traces by using SQL Server Profiler  
  
-   [Create a Trace &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/create-a-trace-sql-server-profiler)  
  
-   [Set Global Trace Options &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/set-global-trace-options-sql-server-profiler)  
  
-   [Specify Events and Data Columns for a Trace File &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/specify-events-and-data-columns-for-a-trace-file-sql-server-profiler)  
  
-   [Create a Transact-SQL Script for Running a Trace &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/create-a-transact-sql-script-for-running-a-trace-sql-server-profiler)  
  
-   [Save Trace Results to a File &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/save-trace-results-to-a-file-sql-server-profiler)  
  
-   [Set a Maximum File Size for a Trace File &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/set-a-maximum-file-size-for-a-trace-file-sql-server-profiler)  
  
-   [Save Trace Results to a Table &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/save-trace-results-to-a-table-sql-server-profiler)  
  
-   [Set a Maximum Table Size for a Trace Table &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/set-a-maximum-table-size-for-a-trace-table-sql-server-profiler)  
  
-   [Filter Events in a Trace &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/filter-events-in-a-trace-sql-server-profiler)  
  
-   [View Filter Information &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/view-filter-information-sql-server-profiler)  
  
-   [Modify a Filter &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/modify-a-filter-sql-server-profiler)  
  
-   [Filter Events Based on the Event Start Time &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/filter-events-based-on-the-event-start-time-sql-server-profiler)  
  
-   [Filter Events Based on the Event End Time &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/filter-events-based-on-the-event-end-time-sql-server-profiler)  
  
-   [Filter Server Process IDs &#40;SPIDs&#41; in a Trace &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/filter-server-process-ids-spids-in-a-trace-sql-server-profiler)  
  
-   [Organize Columns Displayed in a Trace &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/organize-columns-displayed-in-a-trace-sql-server-profiler)  
  
### To start, pause, and stop traces by using SQL Server Profiler  
  
-   [Start a Trace Automatically after Connecting to a Server &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/start-a-trace-automatically-after-connecting-to-a-server-sql-server-profiler)  
  
-   [Pause a Trace &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/pause-a-trace-sql-server-profiler)  
  
-   [Stop a Trace &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/stop-a-trace-sql-server-profiler)  
  
-   [Run a Trace After It Has Been Paused or Stopped &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/run-a-trace-after-it-has-been-paused-or-stopped-sql-server-profiler)  
  
### To open traces and configure how traces are displayed by using SQL Server Profiler  
  
-   [Open a Trace File &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/open-a-trace-file-sql-server-profiler)  
  
-   [Open a Trace Table &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/open-a-trace-table-sql-server-profiler)  
  
-   [Clear a Trace Window &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/clear-a-trace-window-sql-server-profiler)  
  
-   [Close a Trace Window &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/close-a-trace-window-sql-server-profiler)  
  
-   [Set Trace Definition Defaults &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/set-trace-definition-defaults-sql-server-profiler)  
  
-   [Set Trace Display Defaults &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/set-trace-display-defaults-sql-server-profiler)  
  
### To replay traces by using SQL Server Profiler  
  
-   [Replay a Trace File &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/replay-a-trace-file-sql-server-profiler)  
  
-   [Replay a Trace Table &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/replay-a-trace-table-sql-server-profiler)  
  
-   [Replay a Single Event at a Time &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/replay-a-single-event-at-a-time-sql-server-profiler)  
  
-   [Replay to a Breakpoint &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/replay-to-a-breakpoint-sql-server-profiler)  
  
-   [Replay to a Cursor &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/replay-to-a-cursor-sql-server-profiler)  
  
-   [Replay a Transact-SQL Script &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/replay-a-transact-sql-script-sql-server-profiler)  
  
### To create, modify, and use trace templates by using SQL Server Profiler  
  
-   [Create a Trace Template &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/create-a-trace-template-sql-server-profiler)  
  
-   [Modify a Trace Template &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/modify-trace-templates)  
  
-   [Derive a Template from a Running Trace &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/derive-a-template-from-a-running-trace-sql-server-profiler)  
  
-   [Derive a Template from a Trace File or Trace Table &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/derive-a-template-from-a-trace-file-or-trace-table-sql-server-profiler)  
  
-   [Export a Trace Template &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/export-a-trace-template-sql-server-profiler)  
  
-   [Import a Trace Template &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/import-a-trace-template-sql-server-profiler)  
  
### To use SQL Server Profiler traces to collect and monitor server performance  
  
-   [Find a Value or Data Column While Tracing &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/find-a-value-or-data-column-while-tracing-sql-server-profiler)  
  
-   [Save Deadlock Graphs &#40;SQL Server Profiler&#41;](<../../../05_Concurrency/Deadlocks/save_deadlock_graphs_sql_server_profiler.md>)  
  
-   [Save Showplan XML Events Separately &#40;SQL Server Profiler&#41;](<../../../04_Query_Processing/Execution_Plans/save_showplan_xml_events_separately_sql_serve.md>)  
  
-   [Save Showplan XML Statistics Profile Events Separately &#40;SQL Server Profiler&#41;](<../../../04_Query_Processing/Execution_Plans/save_showplan_xml_statistics_profile_events_s.md>)  
  
-   [Extract a Script from a Trace &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/extract-a-script-from-a-trace-sql-server-profiler)  
  
-   [Correlate a Trace with Windows Performance Log Data &#40;SQL Server Profiler&#41;](https://learn.microsoft.com/en-us/sql/tools/sql-server-profiler/correlate-a-trace-with-windows-performance-log-data)
