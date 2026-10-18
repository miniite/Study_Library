---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/extended_events/04_Extended_Events_catalog_views"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events overview - Extended Events catalog views

[← Extended Events tasks](<03_Extended_Events_tasks.md>) · [Extended Events dynamic management views →](<05_Extended_Events_dynamic_management.md>) · section 4/8 of [Extended Events overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Extended Events is a lightweight feature that collects detailed data necessary to monitor and troubleshoot database engine performance in SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Extended Events provides several [catalog views](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/catalog-views-transact-sql). Catalog views tell you about event session *metadata* or *definition*. For information about instances of active event sessions, see [Extended Events dynamic management views](#extended-events-dynamic-management-views).

**Azure SQL Database and SQL database in Fabric**

| Name of catalog view | Description |
| --- | --- |
| [sys.database_event_session_actions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-actions-azure-sql-database) | Returns a row for each action on each event of a database-scoped event session. |
| [sys.database_event_session_events](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-events-azure-sql-database) | Returns a row for each event in a database-scoped event session. |
| [sys.database_event_session_fields](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-fields-azure-sql-database) | Returns a row for each customizable column that was explicitly set on events and targets of a database-scoped session. |
| [sys.database_event_session_targets](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-targets-azure-sql-database) | Returns a row for each event target for a database-scoped event session. |
| [sys.database_event_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-sessions-azure-sql-database) | Returns a row for each database-scoped event session. |

**Azure SQL Managed Instance**

| Name of catalog view | Description |
| --- | --- |
| [sys.server_event_session_actions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-actions-transact-sql) | Returns a row for each action on each event of a server-scoped event session. |
| [sys.server_event_session_events](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-events-transact-sql) | Returns a row for each event in a server-scoped event session. |
| [sys.server_event_session_fields](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-fields-transact-sql) | Returns a row for each customizable column that was explicitly set on events and targets of a server-scoped event session. |
| [sys.server_event_session_targets](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-targets-transact-sql) | Returns a row for each event target for a server-scoped event session. |
| [sys.server_event_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-sessions-transact-sql) | Returns a row for each server-scoped event session. |
| [sys.database_event_session_actions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-actions-azure-sql-database) | Returns a row for each action on each event of a database-scoped event session. |
| [sys.database_event_session_events](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-events-azure-sql-database) | Returns a row for each event in a database-scoped event session. |
| [sys.database_event_session_fields](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-fields-azure-sql-database) | Returns a row for each customizable column that was explicitly set on events and targets of a database-scoped session. |
| [sys.database_event_session_targets](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-session-targets-azure-sql-database) | Returns a row for each event target for a database-scoped event session. |
| [sys.database_event_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-event-sessions-azure-sql-database) | Returns a row for each database-scoped event session. |

**SQL Server**

| Name of catalog view | Description |
| --- | --- |
| [sys.server_event_session_actions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-actions-transact-sql) | Returns a row for each action on each event of a server-scoped event session. |
| [sys.server_event_session_events](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-events-transact-sql) | Returns a row for each event in a server-scoped event session. |
| [sys.server_event_session_fields](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-fields-transact-sql) | Returns a row for each customizable column that was explicitly set on events and targets of a server-scoped event session. |
| [sys.server_event_session_targets](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-targets-transact-sql) | Returns a row for each event target for a server-scoped event session. |
| [sys.server_event_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-sessions-transact-sql) | Returns a row for each server-scoped event session. |

---
