---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/quick_start_extended_events_in_sql_server/06_Terms_and_concepts_in_Extended_Eve"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Extended Events - Terms and concepts in Extended Events

[← Display event session data in SSMS](<05_Display_event_session_data_in_SSMS.md>) · [Extended Event scenarios and usage details →](<07_Extended_Event_scenarios_and_usage.md>) · section 6/8 of [Quickstart: Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - This quickstart helps you use Extended Events, a lightweight performance monitoring system, to collect data to monitor and troubleshoot problems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the terms used for Extended Events, and describes their meanings.

| Term | Description |
| :--- | :--- |
| `event session` | A construct centered around one or more events, plus supporting items like actions are targets. The `CREATE EVENT SESSION` statement creates each event session. You can `ALTER` an event session to start and stop it at will.<br /><br />An event session is sometimes referred to as just a *session*, when the context clarifies it means *event session*.<br />Further details about event sessions are described in: [Extended Events sessions](<../sql_server_extended_events_sessions.md>). |
| `event` | A specific occurrence in the system that is watched for by an active event session.<br /><br />For example, the `sql_statement_completed` event represents the moment that any given T-SQL statement completes. The event can report its duration and other data. |
| `target` | An item that receives the output data from a captured event. The target displays the data to you.<br /><br />Examples include the `event_file` target used earlier in this quick start, and the `ring_buffer` target that keeps the most recent events in memory.<br />Any kind of target can be used for any event session. For details, see [Targets for Extended Events](<../targets_for_extended_events_in_sql_server/_index.md>). |
| `action` | A field known to the event. Data from the field is sent to the target. The action field is closely related to the *predicate filter*. |
| `predicate`, or filter | A test of data in an event field, used so that only an interesting subset of event occurrences are sent to the target.<br /><br />For example, a filter could include only those `sql_statement_completed` event occurrences where the T-SQL statement contained the string `HAVING`. |
| `package` | A name qualifier attached to each item in a set of items that centers around a core of events.<br /><br />For example, a package can have events about T-SQL text. One event could be about all the T-SQL in a batch. Meanwhile another narrower event is about individual T-SQL statements. Further, for any one T-SQL statement, there are `started` and `completed` events.<br />Fields appropriate for the events are also in the package with the events. Most targets are in `package0` and are used with events from many other packages. |
