---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/selects_and_joins_from_system_views_for_exten"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SELECTs and JOINs From System Views for Extended Events

**Learn page, split into 9 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - There are system views of Extended Events, and how to query them, with many examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article explains the two sets of system views that relate to Extended Events. The article illustrates:

- How to `JOIN` various system views.
- How to `SELECT` particular kinds of information from the system views.

<a id="a-foundational-information"></a>

There are two sets of system views for Extended Events:

#### Catalog views

- These views store information about the *definition* of each event session that is created by [CREATE EVENT SESSION (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-event-session-transact-sql). But these views know nothing about whether any sessions have ever started running.
  - For example, if the SSMS **Object Explorer** shows no event sessions are defined, SELECTing from the view `sys.server_event_session_targets` would return zero rows.
- Most of the examples are written for SQL Server and Azure SQL Managed Instance. But with minor edits they would run on Azure SQL Database, and SQL database in Fabric by changing the `server` in the DMV name to `database`:
  - `sys.server_event_session*` is the name prefix on SQL Server and Azure SQL Managed Instance.
  - `sys.database_event_session*` is the name prefix on Azure SQL Database and SQL database in Fabric.
  - For more information on each, see [Extended Events Catalog Views](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/extended-events-catalog-views-transact-sql).

#### Dynamic management views (DMVs)

- Store information about the *current activity* of running event sessions. But these DMVs know little about the definition of the sessions.
  - Even if all event sessions are currently stopped, a `SELECT` from the view `sys.dm_xe_packages` still return rows because various packages are loaded into active memory a server start.
  - For the same reason, `sys.dm_xe_objects` and `sys.dm_xe_object_columns` still return rows.

- Name prefix for Extended Events DMVs is:
  - `sys.dm_xe_*` is the name prefix on SQL Server and Azure SQL Managed Instance.
  - `sys.dm_xe_database_*` is generally the name prefix on Azure SQL Database and SQL database in Fabric.

#### Permissions

To `SELECT` from the system views, the following permission is necessary:

- SQL Server 2019 (15.x) and previous versions require `VIEW SERVER STATE` permission on the server.
- SQL Server 2022 (16.x) and later versions require `VIEW SERVER PERFORMANCE STATE` permission on the server.
- Azure SQL Database and SQL database in Fabric require `VIEW DATABASE PERFORMANCE STATE` permission in the database.

<a id="section_B_catalog_views"></a>
<a id="b_catalog_views"></a>

## Sections (read in order)

1. [Catalog views](<01_Catalog_views.md>)
2. [Dynamic management views (DMVs)](<02_Dynamic_management_views_DMVs.md>)
3. [Dynamic management views (DMVs) - SELECT all available items sorted by type](<03_Dynamic_management_views_DMVs_SELE.md>)
4. [Dynamic management views (DMVs) - Data fields available for your event](<04_Dynamic_management_views_DMVs_Data.md>)
5. [Dynamic management views (DMVs) - sys.dm_xe_map_values and event fields](<05_Dynamic_management_views_DMVs_sys.md>)
6. [Dynamic management views (DMVs) - Parameters for targets](<06_Dynamic_management_views_DMVs_Para.md>)
7. [Dynamic management views (DMVs) - DMV SELECT casting target_data column to XML](<07_Dynamic_management_views_DMVs_DMV.md>)
8. [Dynamic management views (DMVs) - SELECT from a function to retrieve event_file data from disk drive](<08_Dynamic_management_views_DMVs_SELE.md>)
9. [Related content](<09_Related_content.md>)
