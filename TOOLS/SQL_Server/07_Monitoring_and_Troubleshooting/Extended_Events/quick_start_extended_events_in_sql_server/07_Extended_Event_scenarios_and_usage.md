---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/quick_start_extended_events_in_sql_server/07_Extended_Event_scenarios_and_usage"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Extended Events - Extended Event scenarios and usage details

[← Terms and concepts in Extended Events](<06_Terms_and_concepts_in_Extended_Eve.md>) · [Appendix: Queries to find Extended Event permission holders →](<08_Appendix_Queries_to_find_Extended.md>) · section 7/8 of [Quickstart: Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - This quickstart helps you use Extended Events, a lightweight performance monitoring system, to collect data to monitor and troubleshoot problems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are numerous scenarios for using Extended Events to monitor and troubleshoot the database engine and query workloads. The following articles provide examples using lock-related scenarios:

- [Find the Objects That Have the Most Locks Taken on Them](<../find_the_objects_that_have_the_most_locks_tak.md>)
  - This scenario uses the [histogram](<../targets_for_extended_events_in_sql_server/08_histogram_target.md#histogram-target>) target, which processes the raw event data before displaying it to you in a summarized (bucketized) form.
- [Determine Which Queries Are Holding Locks](<../determine_which_queries_are_holding_locks.md>)
  - This scenario uses the [pair_matching](<../targets_for_extended_events_in_sql_server/_index.md>) target, where the pair of events is `sqlserver.lock_acquire` and `sqlserver.lock_release`.

### How to discover events available in packages

The following query returns a row for each available event whose name contains the three character string `sql`. You can edit the `LIKE` clause to search for different event names. The result set also identifies the package that contains the event.

```sql
SELECT -- Find an event you want.
    p.name AS [Package-Name],
    o.object_type,
    o.name AS [Object-Name],
    o.description AS [Object-Descr],
    p.guid AS [Package-Guid]
FROM sys.dm_xe_packages AS p
INNER JOIN sys.dm_xe_objects AS o
    ON p.guid = o.package_guid
WHERE o.object_type = 'event' --'action'  --'target'
    AND p.name LIKE '%'
    AND o.name LIKE '%sql%'
ORDER BY p.name,
    o.object_type,
    o.name;
```

The following result example shows the returned row, pivoted here into the format of `column name = value`. The data is from the `sql_statement_completed` event that was used in the preceding example steps. The description of the object (an event, in this example) serves as a documentation string.

```output
Package-Name = sqlserver
object_type  = event
Object-Name  = sql_statement_completed
Object-Descr = Occurs when a Transact-SQL statement has completed.
Package-Guid = 655FD93F-3364-40D5-B2BA-330F7FFB6491
```

### Find events using SSMS UI

Another option for finding events by name is to use the **New Session > Events > Event library** dialog that is shown in a preceding screenshot. You can type a partial event name and find all matching event names.

### SQL Trace event classes

A description of using Extended Events with SQL Trace event classes and columns is available at: [View the Extended Events Equivalents to SQL Trace Event Classes](<../view_the_extended_events_equivalents_to_sql_t.md>).

### Event Tracing for Windows (ETW)

Descriptions of using Extended Events with Event Tracing for Windows (ETW) are available at:

- [Event Tracing for Windows target](<../event_tracing_for_windows_target.md>)
- [Monitor System Activity Using Extended Events](<../monitor_system_activity_using_extended_events.md>)

### System event sessions

In SQL Server and Azure SQL Managed Instance, several system event sessions are created by default and configured to start when the database engine is started. Like most event sessions, they consume a small amount of resources and don't materially affect workload performance. Microsoft recommends that these sessions remain enabled and running. The health sessions, particularly the [system_health](<../use_the_system_health_session.md>) session, are often useful for monitoring and troubleshooting.

You can see these event sessions in the SSMS Object Explorer under **Management > Extended Events > Sessions**. For example, in SQL Server, these system event sessions are:

- `AlwaysOn_health`
- `system_health`
- `telemetry_events`

### PowerShell provider

You can manage Extended Events by using the SQL Server PowerShell provider. For more information, see [Use the PowerShell Provider for Extended Events](<../use_the_powershell_provider_for_extended_even.md>).

### System views

The system views for Extended Events include:

- *Catalog views:* for information about event sessions defined by `CREATE EVENT SESSION`.
- *Dynamic management views (DMVs):* for information about active (started) event sessions.

[SELECTs and JOINs From System Views for Extended Events in SQL Server](<../selects_and_joins_from_system_views_for_exten/_index.md>) provides information about:

- How to join the views
- Several useful queries based on these views
- The correlation between:
  - View columns
  - `CREATE EVENT SESSION` clauses
  - The SSMS UI

<a id="appendix1"></a>
