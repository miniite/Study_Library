---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/extended_events/01_Benefits_of_Extended_Events_Extend"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events overview - Benefits of Extended Events + Extended Events concepts

[← overview](<_index.md>) · [Extended Events architecture →](<02_Extended_Events_architecture.md>) · section 1/8 of [Extended Events overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Extended Events is a lightweight feature that collects detailed data necessary to monitor and troubleshoot database engine performance in SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Benefits of Extended Events

Extended Events is a lightweight performance monitoring system that uses minimal system resources while providing a detailed, in-depth view of the database engine. SQL Server Management Studio provides a graphical user interface for Extended Events to create, modify, and drop event sessions and to display and analyze session data. To learn more about Extended Events support in Management Studio, see:

- [Manage Event Sessions in the Object Explorer](<../manage_event_sessions_in_the_object_explorer.md>)
- [Use the SSMS XEvent Profiler](<../use_the_ssms_xe_profiler.md>)

Extended Events builds on the existing concepts from Event Tracing for Windows (ETW), such as *event* and *event consumer*, and introduces new concepts such as *action* and *predicate*.

The following table provides documentation references to understand the concepts in Extended Events.

| Article | Description |
| --- | --- |
| [Extended Events packages](<../sql_server_extended_events_packages.md>) | Describes the Extended Events packages that contain objects. These objects are used to obtain and process data when an Extended Events session is running. |
| [Extended Events targets](<../targets_for_extended_events_in_sql_server/_index.md>) | Describes the event consumers that can receive data during an event session. |
| [Extended Events engine](<../sql_server_extended_events_engine.md>) | Describes the engine that implements and manages an Extended Events session. |
| [Extended Events sessions](<../sql_server_extended_events_sessions.md>) | Describes the Extended Events session. |
