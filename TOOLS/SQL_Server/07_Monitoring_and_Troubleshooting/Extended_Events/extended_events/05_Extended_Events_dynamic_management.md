---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/extended_events/05_Extended_Events_dynamic_management"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events overview - Extended Events dynamic management views

[← Extended Events catalog views](<04_Extended_Events_catalog_views.md>) · [Permissions →](<06_Permissions.md>) · section 5/8 of [Extended Events overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Extended Events is a lightweight feature that collects detailed data necessary to monitor and troubleshoot database engine performance in SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Extended Events provides several [dynamic management views (DMVs)](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/extended-events-dynamic-management-views). DMVs return information about *active* (started) event sessions, such as session and target statistics.

**Azure SQL Database and SQL database in Fabric**

| Name of DMV | Description |
| --- | --- |
| [sys.dm_xe_database_session_event_actions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-database-session-event-actions-azure-sql-database) | Returns information about database-scoped event session actions. |
| [sys.dm_xe_database_session_events](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-database-session-events-azure-sql-database) | Returns information about database-scoped event session events. |
| [sys.dm_xe_database_session_object_columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-database-session-object-columns-azure-sql-database) | Shows the configuration values for objects that are bound to a database-scoped session. |
| [sys.dm_xe_database_session_targets](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-database-session-targets-azure-sql-database) | Returns information about database-scoped event session targets. |
| [sys.dm_xe_database_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-database-sessions-azure-sql-database) | Returns a row for each database-scoped event session running in the current database. |

**Azure SQL Managed Instance**

| Name of DMV | Description |
| --- | --- |
| [sys.dm_xe_session_event_actions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-event-actions-transact-sql) | Returns information about server-scoped event session actions. |
| [sys.dm_xe_session_events](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-events-transact-sql) | Returns information about server-scoped event session events. |
| [sys.dm_xe_session_object_columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-object-columns-transact-sql) | Shows the configuration values for objects that are bound to a server-scoped session. |
| [sys.dm_xe_session_targets](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-targets-transact-sql) | Returns information about server-scoped event session targets. |
| [sys.dm_xe_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-sessions-transact-sql) | Returns a row for each server-scoped event session running on the server. |
| [sys.dm_xe_database_session_event_actions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-database-session-event-actions-azure-sql-database) | Returns information about database-scoped event session actions. |
| [sys.dm_xe_database_session_events](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-database-session-events-azure-sql-database) | Returns information about database-scoped event session events. |
| [sys.dm_xe_database_session_object_columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-database-session-object-columns-azure-sql-database) | Shows the configuration values for objects that are bound to a database-scoped session. |
| [sys.dm_xe_database_session_targets](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-database-session-targets-azure-sql-database) | Returns information about database-scoped event session targets. |
| [sys.dm_xe_database_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-database-sessions-azure-sql-database) | Returns a row for each database-scoped event session running in the current database. |

**SQL Server**

| Name of DMV | Description |
| --- | --- |
| [sys.dm_xe_session_event_actions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-event-actions-transact-sql) | Returns information about server-scoped event session actions. |
| [sys.dm_xe_session_events](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-events-transact-sql) | Returns information about server-scoped event session events. |
| [sys.dm_xe_session_object_columns](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-object-columns-transact-sql) | Shows the configuration values for objects that are bound to a server-scoped session. |
| [sys.dm_xe_session_targets](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-targets-transact-sql) | Returns information about server-scoped event session targets. |
| [sys.dm_xe_sessions](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-sessions-transact-sql) | Returns a row for each server-scoped event session running on the server. |

---
