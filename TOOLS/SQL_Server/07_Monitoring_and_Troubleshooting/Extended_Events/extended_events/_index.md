---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/extended_events"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events overview

**Learn page, split into 8 sections** · `overview` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events)

<!-- explainer:start -->
> **From Microsoft Learn** - Extended Events is a lightweight feature that collects detailed data necessary to monitor and troubleshoot database engine performance in SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/extended-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The Extended Events (XEvents) architecture enables users to collect as much or as little data as is necessary to monitor, identify, or troubleshoot performance in SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric. Extended Events is highly configurable, lightweight, and scales well. For more information, see [Extended Events Architecture](#extended-events-architecture).

Extended Events replace the deprecated [SQL Trace](https://learn.microsoft.com/en-us/sql/relational-databases/sql-trace/sql-trace) and SQL Server Profiler features.

To get started with Extended Events, use [Quickstart: Extended Events](<../quick_start_extended_events_in_sql_server/_index.md>).

> **Note**
> For Azure SQL Database, SQL database in Fabric, and SQL Managed Instance, [code examples can differ](#code-examples-can-differ-for-azure-sql-database-and-sql-managed-instance) because the files for the `event_file` target are stored in Azure Storage. For more information, see [Extended Events in Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/xevent-db-diff-from-svr).

## Sections (read in order)

1. [Benefits of Extended Events + Extended Events concepts](<01_Benefits_of_Extended_Events_Extend.md>)
2. [Extended Events architecture](<02_Extended_Events_architecture.md>)
3. [Extended Events tasks](<03_Extended_Events_tasks.md>)
4. [Extended Events catalog views](<04_Extended_Events_catalog_views.md>)
5. [Extended Events dynamic management views](<05_Extended_Events_dynamic_management.md>)
6. [Permissions](<06_Permissions.md>)
7. [Code examples can differ for Azure SQL Database, SQL database in Fabric, and SQL Managed Instance](<07_Code_examples_can_differ_for_Azure.md>)
8. [Related content](<08_Related_content.md>)
