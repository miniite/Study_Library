---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/extended_events_tools"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events-tools"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events Tools

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events-tools)

<!-- explainer:start -->
> **From Microsoft Learn** - These tools create and manage SQL Server Extended Events sessions. In addition to sessions you create, there is a default system health session on the server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events-tools](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events-tools); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  You can use the following tools to create and manage SQL Server Extended Events sessions:  
  
-   Data Definition Language (DDL) statements. These enable you to create and modify an Extended Events session.  
  
-   Dynamic management views, catalog views and system tables. These enable you to obtain session data and metadata by using Transact-SQL statements. The system tables help you determine the existing Extended Events equivalents for SQL Trace event classes and columns.  
  
-   The **Extended Events** node of Object Explorer. This enables you to start, stop or delete a session, or to import and export session templates.  
  
-   The SQL Server PowerShell provider. This is a powerful tool that you can use to create, alter, and manage Extended Events sessions. For more information, see [Use the PowerShell Provider for Extended Events](<use_the_powershell_provider_for_extended_even.md>).  
  
-   SQL Server Management Studio. This enables you to create and execute the code samples that are provided in the Extended Events topics. For more information, see [Object Explorer](https://learn.microsoft.com/en-us/ssms/object/object-explorer).  
  
 In addition to sessions that you create, a default system health session exists on the server. The session collects system data that you can use to help troubleshoot performance issues. For more information, see [Use the system_health Session](<use_the_system_health_session.md>).  
  
## DDL Statements  
 Use the following DDL statements to create, change, and drop an Extended Events session.  
  
|Name|Description|  
|----------|-----------------|  
|[CREATE EVENT SESSION &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-event-session-transact-sql)|Creates an Extended Event session object that identifies the source of the events, the event session targets, and the event session parameters.|  
|[ALTER EVENT SESSION &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-event-session-transact-sql)|Starts or stops an event session or changes an event session configuration.|  
|[DROP EVENT SESSION &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/t-sql/statements/drop-event-session-transact-sql)|Drops an event session.|  
  
## Catalog Views  
 Use the following catalog views to obtain the metadata that is created when you create an event session.  
  
|Name|Description|  
|----------|-----------------|  
|[sys.server_event_sessions &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-sessions-transact-sql)|Lists all event session definitions.|  
|[sys.server_event_session_actions &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-actions-transact-sql)|Returns a row for each action on each event of an event session.|  
|[sys.server_event_session_events &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-events-transact-sql)|Returns a row for each event in an event session.|  
|[sys.server_event_session_fields &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-fields-transact-sql)|Returns a row for each customizable column that was explicitly set on events and targets.|  
|[sys.server_event_session_targets &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-server-event-session-targets-transact-sql)|Returns a row for each event target for an event session.|  
  
## Dynamic Management Views  
 Use the following dynamic management views to obtain session metadata and session data. The metadata is obtained from the catalog views, and the session data is created when you start and run an event session.  
  
> **Note**
>  These views do not contain session data until a session starts.  
  
|Name|Description|  
|----------|-----------------|  
|[sys.dm_os_dispatcher_pools &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-os-dispatcher-pools-transact-sql)|Returns information about session dispatcher pools.|  
|[sys.dm_xe_objects &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-objects-transact-sql)|Returns a row for each object that is exposed by an event package.|  
|[sys.dm_xe_object_columns &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-object-columns-transact-sql)|Returns the schema information for all the objects.|  
|[sys.dm_xe_packages &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-packages-transact-sql)|Lists all the packages registered with the Extended Events engine.|  
|[sys.dm_xe_sessions &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-sessions-transact-sql)|Returns information about an active Extended Events session.|  
|[sys.dm_xe_session_targets &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-targets-transact-sql)|Returns information about session targets.|  
|[sys.dm_xe_session_events &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-events-transact-sql)|Returns information about session events.|  
|[sys.dm_xe_session_event_actions &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-event-actions-transact-sql)|Returns information about event session actions.|  
|[sys.dm_xe_map_values &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-map-values-transact-sql)|Provides a mapping of internal numeric keys to human-readable text.|  
|[sys.dm_xe_session_object_columns &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/sys-dm-xe-session-object-columns-transact-sql)|Shows the configuration values for objects that are bound to a session.|  
  
## System Tables  
 Use the following system tables to obtain information about the Extended Events equivalents for SQL Trace event classes and columns.  
  
|Name|Description|  
|----------|-----------------|  
|[trace_xe_event_map &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/extended-events-tables-trace-xe-event-map)|Contains one row for each Extended Events event that is mapped to a SQL Trace event class.|  
|[trace_xe_action_map &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/extended-events-tables-trace-xe-action-map)|Contains one row for each Extended Events action that is mapped to a SQL Trace column ID.|  
  
## Related content

- [Dynamic Management Views and Functions &#40;Transact-SQL&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/system-dynamic-management-objects)
- [System catalog views (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/catalog-views-transact-sql)
- [System Tables (Transact-SQL)](https://learn.microsoft.com/en-us/sql/relational-databases/system-tables/system-tables-transact-sql)
- [Use the system_health session](<use_the_system_health_session.md>)
- [Use the PowerShell Provider for Extended Events](<use_the_powershell_provider_for_extended_even.md>)
