---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/quick_start_extended_events_in_sql_server/05_Display_event_session_data_in_SSMS"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Extended Events - Display event session data in SSMS

[← Test an event session](<04_Test_an_event_session.md>) · [Terms and concepts in Extended Events →](<06_Terms_and_concepts_in_Extended_Eve.md>) · section 5/8 of [Quickstart: Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - This quickstart helps you use Extended Events, a lightweight performance monitoring system, to collect data to monitor and troubleshoot problems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are several advanced features in the SSMS UI you can use to view the data captured by an event session. For more information, see [View event data in SQL Server Management Studio](<../advanced_viewing_of_target_data_from_extended/_index.md>).

You start with context menu options labeled **View Target Data** and **Watch Live Data**.

### View target data

In the SSMS Object Explorer, you can right-click the target node that is under your event session node, for example, **package0.event_counter**. In the context menu, select **View Target Data**. SSMS displays the data.

The display isn't updated as new events occur in a session. But you can select **View Target Data** again.

### Watch live data

In the SSMS Object Explorer, you can right-click your event session node. In the context menu, select **Watch Live Data**. SSMS displays incoming data as it continues to arrive in real time.
