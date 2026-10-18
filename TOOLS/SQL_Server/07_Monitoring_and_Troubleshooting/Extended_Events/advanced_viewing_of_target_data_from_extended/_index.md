---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/advanced_viewing_of_target_data_from_extended"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/advanced-viewing-of-target-data-from-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# View event data in SQL Server Management Studio

**Learn page, split into 2 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/advanced-viewing-of-target-data-from-extended-events-in-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - Use SQL Server Management Studio to view target data from Extended Events in detail. You can view, export, filter, and aggregate event data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/advanced-viewing-of-target-data-from-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/advanced-viewing-of-target-data-from-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article describes how you can use SQL Server Management Studio (SSMS) to view target data from Extended Events. The article explains how to:

- Open and view the target data, in various ways.
- Export the target data to various formats, by using the special menu or toolbar for Extended Events.
- Manipulate the data while viewing, or before exporting. You can view, export, filter, and aggregate event data.

### Prerequisites

The present article assumes you already know how to create and start an event session. Instructions on how to create an event session are demonstrated early in the following article:

[Quickstart: Extended Events](<../quick_start_extended_events_in_sql_server/_index.md>)

Install the latest version of [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/install/install).

### Differences with Azure SQL Database

There are certain differences between Extended Events in SQL Server and in Azure SQL Database.

- For Azure SQL Database, the `event_file` target can't be a file on the local disk drive. Instead, an Azure Storage container must be used. When you're connected to database in Azure SQL Database, the SSMS UI asks for a storage container, instead of a local path and file name.
- In the SSMS UI, **Watch live data** is disabled. This is because that feature isn't available for Azure SQL Database.
- A few Extended Events sessions are installed with SQL Server, for example the `system_health` session. These sessions aren't available for Azure SQL Database.

The present article is written from the perspective of SQL Server. The article uses the `event_file` target, which is implemented differently in Extended Events for SQL Server and for Azure SQL Database.

For documentation about Extended Events that is specific to Azure SQL Database, see [Extended Events in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/xevent-db-diff-from-svr).

## Sections (read in order)

1. [Open the SSMS event viewer UI + View event_file data in SSMS](<01_Open_the_SSMS_event_viewer_UI_View.md>)
2. [Manipulate data in the display](<02_Manipulate_data_in_the_display.md>)
