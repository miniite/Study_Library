---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/targets_for_extended_events_in_sql_server"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events targets

**Learn page, split into 10 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server)

<!-- explainer:start -->
> **From Microsoft Learn** - This article explains different targets for Extended Events sessions. Learn about target abilities in gathering and reporting data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article explains when and how to use Extended Events targets. For each target, the article describes:

- Its abilities in gathering and reporting event data
- Examples of event sessions using the target

The following table describes the availability of each target type in different SQL platforms.

| Target type | SQL Server | Azure SQL Database and SQL database in Fabric | Azure SQL Managed Instance |
| --- | --- | --- | --- |
| [event_file](#event_file-target) | Yes | Yes | Yes |
| [ring_buffer](#ring_buffer-target) | Yes | Yes | Yes |
| [event_stream](#event_stream-target) | Yes | Yes | Yes |
| [histogram](#histogram-target) | Yes | Yes | Yes |
| [event_counter](#event_counter-target) | Yes | Yes | Yes |
| [pair_matching](#pair_matching-target) | Yes | No | No |
| [etw_classic_sync_target](#etw_classic_sync_target-target) | Yes | No | No |

Unless noted differently, targets process the data they receive asynchronously.

To make the most use of this article, you should:

- Be familiar with the basics of Extended Events, as described in [Quickstart: Extended Events](<../quick_start_extended_events_in_sql_server/_index.md>).
- Use a recent version of [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/sql-server-management-studio-ssms).

## Sections (read in order)

1. [event_file target](<01_event_file_target.md>)
2. [event_file target - Create an event session with event_file target in the local file system](<02_event_file_target_Create_an_event.md>)
3. [event_file target - Create an event session with event_file target in Azure Storage](<03_event_file_target_Create_an_event.md>)
4. [event_file target - Troubleshoot event sessions with event_file target in Azure Storage](<04_event_file_target_Troubleshoot_eve.md>)
5. [event_file target - sys.fn_xe_file_target_read_file() function](<05_event_file_target_sys_fn_xe_file_t.md>)
6. [ring_buffer target](<06_ring_buffer_target.md>)
7. [event_stream target](<07_event_stream_target.md>)
8. [histogram target](<08_histogram_target.md>)
9. [event_counter target](<09_event_counter_target.md>)
10. [pair_matching target](<10_pair_matching_target.md>)
