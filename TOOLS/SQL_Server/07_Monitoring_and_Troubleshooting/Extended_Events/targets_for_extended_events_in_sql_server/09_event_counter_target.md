---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/targets_for_extended_events_in_sql_server/09_event_counter_target"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events targets - event_counter target

[← histogram target](<08_histogram_target.md>) · [pair_matching target →](<10_pair_matching_target.md>) · section 9/10 of [Extended Events targets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - This article explains different targets for Extended Events sessions. Learn about target abilities in gathering and reporting data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `event_counter` target counts how many times each specified event occurs.

The `event_counter` target has no parameters and processes the data it receives synchronously.

### Create an event session with an event_counter target

Here's an example of creating an event session with a `event_counter` target. The session counts the first four `checkpoint_begin` events and then stops counting because its predicate limits the number of events sent to targets to four. You can generate the `checkpoint_begin` event for this example by executing the `CHECKPOINT` command.

To use this example in Azure SQL Database or SQL database in Fabric, replace `ON SERVER` with `ON DATABASE`.

```sql
CREATE EVENT SESSION event_counter_checkpoint_begin
ON SERVER
ADD EVENT sqlserver.checkpoint_begin
(
    WHERE package0.counter <= 4
)
ADD TARGET package0.event_counter
WITH
(
    MAX_MEMORY = 4096 KB,
    MAX_DISPATCH_LATENCY = 3 SECONDS
);
```

To start the event session, execute the following statement:

```sql
ALTER EVENT SESSION event_counter_checkpoint_begin
ON SERVER
STATE = START;
```

To view the collected data in SSMS, expand the session node and select the `package0.event_counter` target. The data is displayed in a three-column grid. Each row represents an event with a count of its occurrences.

Here's how the data captured by the `event_counter` target in this example might look after four checkpoints occur.

```output
package_name   event_name         count
------------   ----------------   -----
sqlserver      checkpoint_begin   4
```
