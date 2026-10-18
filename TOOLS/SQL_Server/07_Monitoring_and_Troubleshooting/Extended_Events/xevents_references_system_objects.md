---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/xevents_references_system_objects"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/xevents-references-system-objects"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# System objects that support Extended Events

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/xevents-references-system-objects)

<!-- explainer:start -->
> **From Microsoft Learn** - These resources relate to Extended Events, including how system objects support them, how SQL Server uses them, and aspects particular to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/xevents-references-system-objects](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/xevents-references-system-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The present article provides links to other articles that relate to Extended Events.

The lists are not necessarily complete.

## System tables

- [Extended Events Tables - trace_xe_action_map](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/extended-events-tables-trace-xe-action-map)

- [Extended Events Tables - trace_xe_event_map](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/extended-events-tables-trace-xe-event-map)

## System catalog views

- [Extended Events Catalog Views (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/extended-events-catalog-views-transact-sql)

- [sys.server_event_sessions (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-sessions-transact-sql)

- [sys.server_event_session_actions (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-actions-transact-sql)

- [sys.server_event_session_events (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-events-transact-sql)

- [sys.server_event_session_fields (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-fields-transact-sql)

- [sys.server_event_session_targets (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-targets-transact-sql)

## Other system objects

- [Extended Events Dynamic Management Views](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/extended-events-dynamic-management-views)

## Uses of Extended Events by SQL Server itself

This list is not meant to be complete.

- [Accessing Diagnostic Information in the Extended Events Log](https://learn.microsoft.com/en-us/sql/relational-databases/native-client/features/accessing-diagnostic-information-in-the-extended-events-log)

- [Configure Extended Events for Always On availability groups](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/always-on-extended-events)

- [Extended Events for Stretch Database](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server/stretch-database/extended-events-for-stretch-database)

<a id="azure-sql-database-and-extended-events"></a>

## Azure SQL Database and SQL database in Fabric extended events

- [Extended Events in Azure SQL Database](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-xevent-db-diff-from-svr)

- [sys.database_event_session_targets (Azure SQL Database)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-targets-azure-sql-database)

- [sys.database_event_session_fields (Azure SQL Database)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-fields-azure-sql-database)

- [sys.database_event_session_events (Azure SQL Database)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-events-azure-sql-database)

- [sys.database_event_session_actions (Azure SQL Database)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-actions-azure-sql-database)
