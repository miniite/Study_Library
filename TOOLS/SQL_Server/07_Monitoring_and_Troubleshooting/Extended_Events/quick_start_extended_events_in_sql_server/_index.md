---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/quick_start_extended_events_in_sql_server"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Extended Events

**Learn page, split into 8 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - This quickstart helps you use Extended Events, a lightweight performance monitoring system, to collect data to monitor and troubleshoot problems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Extended Events is a lightweight performance monitoring feature that enables users to collect data to monitor and troubleshoot problems. By using Extended Events, you can see details of the database engine internal operations that are relevant for performance monitoring and troubleshooting purposes. To learn more about Extended Events, see [Extended Events overview](<../extended_events/_index.md>).

This article aims to help SQL administrators, engineers, and developers who are new to Extended Events, and who want to start using it and see event data in just a few minutes.

Extended Events is also known as *XEvents*, and sometimes just *XE*.

After reading this article, you can:

- See how to create an event session in SQL Server Management Studio (SSMS), with example screenshots.
- Correlate screenshots to equivalent Transact-SQL statements.
- Understand in detail the terms and concepts behind the SSMS user interface and XEvents T-SQL statements.
- Learn how to test your event session.
- Understand session results, including:
  - Available options for result storage
  - Processed versus raw results
  - Tools for viewing the results in different ways and on different time scales
- See how you can search for and discover all the available events.
- Understand the relationships among Extended Events system views.

> **Tip**
> For more information about Extended Events in Azure SQL Database, including code samples, see [Extended Events in Azure SQL Database and Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/database/xevent-db-diff-from-svr).

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Create an event session in SSMS](<02_Create_an_event_session_in_SSMS.md>)
3. [Create an event session using T-SQL](<03_Create_an_event_session_using_T_SQ.md>)
4. [Test an event session](<04_Test_an_event_session.md>)
5. [Display event session data in SSMS](<05_Display_event_session_data_in_SSMS.md>)
6. [Terms and concepts in Extended Events](<06_Terms_and_concepts_in_Extended_Eve.md>)
7. [Extended Event scenarios and usage details](<07_Extended_Event_scenarios_and_usage.md>)
8. [Appendix: Queries to find Extended Event permission holders](<08_Appendix_Queries_to_find_Extended.md>)
