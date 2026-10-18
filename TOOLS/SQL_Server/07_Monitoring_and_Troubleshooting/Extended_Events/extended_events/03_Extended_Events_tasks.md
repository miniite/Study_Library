---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/extended_events/03_Extended_Events_tasks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events overview - Extended Events tasks

[← Extended Events architecture](<02_Extended_Events_architecture.md>) · [Extended Events catalog views →](<04_Extended_Events_catalog_views.md>) · section 3/8 of [Extended Events overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Extended Events is a lightweight feature that collects detailed data necessary to monitor and troubleshoot database engine performance in SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using Management Studio or Transact-SQL to execute Transact-SQL Data Definition Language (DDL) statements, consume dynamic management views and functions, or catalog views, you can create simple or complex SQL Server Extended Events troubleshooting solutions for your SQL Server environment.

| Task description | Article |
| --- | --- |
| Use the **Object Explorer** to manage event sessions. | [Manage Event Sessions in the Object Explorer](<../manage_event_sessions_in_the_object_explorer.md>) |
| Describes how to use available Extended Events targets. | [Extended Events targets](<../targets_for_extended_events_in_sql_server/_index.md>) |
| Describes how to view and refresh target data. | [View event data in SQL Server Management Studio](<../advanced_viewing_of_target_data_from_extended/_index.md>) |
| Describes the architecture of Extended Events sessions. | [Extended Events sessions](<../sql_server_extended_events_sessions.md>) |
| Describes how to use Extended Events tools to create and manage your Extended Events sessions. | [Extended Events Tools](<../extended_events_tools.md>) |
| Describes how to alter an Extended Events session. | [Alter an Extended Events Session](<../alter_an_extended_events_session.md>) |
| Describes how to get information about the fields associated with the events. | [Get the Fields for All Events](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2016/bb677249(v=sql.130)) |
| Describes how to find out what events are available in the registered packages. | [SELECTs and JOINs From System Views for Extended Events](<../selects_and_joins_from_system_views_for_exten/_index.md>) |
| Describes how to view the Extended Events events and actions that are equivalent to each SQL Trace event and its associated columns. | [View the Extended Events Equivalents to SQL Trace Event Classes](<../view_the_extended_events_equivalents_to_sql_t.md>) |
| Describes how to convert an existing SQL Trace script to an Extended Events session. | [Convert an Existing SQL Trace Script to an Extended Events Session](<../convert_an_existing_sql_trace_script_to_an_ex/_index.md>) |
| Describes how to determine which queries are holding the lock, the plan of the query, and the Transact-SQL stack at the time the lock was taken. | [Determine Which Queries Are Holding Locks](<../determine_which_queries_are_holding_locks.md>) |
| Describes how to identify the source of locks. | [Find the Objects That Have the Most Locks Taken on Them](<../find_the_objects_that_have_the_most_locks_tak.md>) |
| Describes how to use Extended Events with Event Tracing for Windows to monitor system activity. | [Monitor System Activity Using Extended Events](<../monitor_system_activity_using_extended_events.md>) |
| Using Catalog Views and Dynamic Management Views (DMVs) for Extended Events | [SELECTs and JOINs From System Views for Extended Events](<../selects_and_joins_from_system_views_for_exten/_index.md>) |
