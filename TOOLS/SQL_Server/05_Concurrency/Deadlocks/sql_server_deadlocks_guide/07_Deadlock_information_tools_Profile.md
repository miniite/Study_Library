---
id: "TOOLS/SQL_Server/05_Concurrency/Deadlocks/sql_server_deadlocks_guide/07_Deadlock_information_tools_Profile"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Deadlocks"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deadlocks guide - Deadlock information tools - Profiler deadlock graph event

[← Deadlock information tools - Trace flag 1204 and trace flag 1222](<06_Deadlock_information_tools_Trace_f.md>) · [Handle deadlocks →](<08_Handle_deadlocks.md>) · section 7/12 of [Deadlocks guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Learn about deadlocks in the SQL Server Database Engine.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-deadlocks-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Profiler has an event that presents a graphical depiction of the tasks and resources involved in a deadlock. The following example shows the output from SQL Profiler when the deadlock graph event is turned on.

The SQL Profiler and SQL Trace features are deprecated and replaced by Extended Events. Extended Events has a smaller performance overhead, and is more configurable than SQL Trace. Consider using the [Extended Events deadlock event](#deadlock_xevent) instead of tracing deadlocks in SQL Profiler.

![Screenshot from SSMS of the visual deadlock graph from a SQL trace.](<../../../_media/profiler_deadlock_graph_053fde.png>)

For more information about the deadlock event, see [Lock:Deadlock Event Class](https://learn.microsoft.com/en-us/sql/relational-databases/event-classes/lock-deadlock-event-class). For more information about SQL Profiler deadlock graphs, see [Save deadlock graphs (SQL Server Profiler)](<../save_deadlock_graphs_sql_server_profiler.md>).

Extended Events provides equivalents of SQL Trace event classes. For more information, see [View the Extended Events Equivalents to SQL Trace Event Classes](<../../../07_Monitoring_and_Troubleshooting/Extended_Events/view_the_extended_events_equivalents_to_sql_t.md>). Extended Events is recommended over SQL Trace.
