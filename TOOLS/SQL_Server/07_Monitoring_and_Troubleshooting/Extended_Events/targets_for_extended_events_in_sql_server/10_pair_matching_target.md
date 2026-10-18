---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/targets_for_extended_events_in_sql_server/10_pair_matching_target"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events targets - pair_matching target

[← event_counter target](<09_event_counter_target.md>) · [overview ↑](<_index.md>) · section 10/10 of [Extended Events targets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - This article explains different targets for Extended Events sessions. Learn about target abilities in gathering and reporting data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `pair_matching` target enables you to detect start events that occur without a corresponding end event. For instance, you can find a `lock_acquired` event without a matching `lock_released` event, which might indicate that a long-running transaction is holding locks.

Extended Events doesn't automatically match the start and end events. Instead, you define the matching logic in the `pair_matching` target specification in the `CREATE EVENT SESSION` statement. When a start and end event are matched, the target discards the pair but retains unmatched start events.

### Create an event session with an pair_matching target

For this example, we create an example table named `T1`, insert three rows, and obtain the `object_id` value for this table. For simplicity, we create the table in the `tempdb` database in this example. If you use a different database, adjust the database name in the T-SQL example code that follows.

```sql
CREATE TABLE T1 (id INT PRIMARY KEY);

INSERT INTO T1 (id)
VALUES (1), (2), (3);

SELECT OBJECT_ID('T1') AS object_id;
-- object_id = 1029578706
```

The following event session collects two events, `lock_acquired` and `lock_released`. It also has two targets. One is the `event_counter` target that provides the number of occurrences for each event. The other is the `pair_matching` target that defines the logic to match the start `lock_acquired` event and the end `lock_released` event into pairs.

The sequence of comma-delimited fields assigned to `BEGIN_MATCHING_COLUMNS` and `END_MATCHING_COLUMNS` must be the same. No tabs or newlines are allowed between the fields mentioned in the comma-delimited value, although spaces are allowed.

In the event session definition, we use an event predicate to collect only those events in the `tempdb` database where the `object_id` in the event matches the object ID of table `T1`. Adjust the predicate in the `WHERE` clause to use the object ID of your table.

To use this example in Azure SQL Database or SQL database in Fabric, replace `ON SERVER` with `ON DATABASE`.

```sql
CREATE EVENT SESSION pair_matching_lock_acquired_released
ON SERVER
ADD EVENT sqlserver.lock_acquired
(
    SET COLLECT_DATABASE_NAME = 1,
        COLLECT_RESOURCE_DESCRIPTION = 1
    ACTION (sqlserver.transaction_id)
    WHERE (database_name = 'tempdb'
           AND object_id = 1029578706)
),
ADD EVENT sqlserver.lock_released
(
    SET COLLECT_DATABASE_NAME = 1,
        COLLECT_RESOURCE_DESCRIPTION = 1
    ACTION (sqlserver.transaction_id)
    WHERE (database_name = 'tempdb'
           AND object_id = 1029578706)
)
ADD TARGET package0.event_counter,
ADD TARGET package0.pair_matching
(
    SET BEGIN_EVENT = N'sqlserver.lock_acquired',
        BEGIN_MATCHING_COLUMNS = N'resource_0, resource_1, resource_2, transaction_id, database_id',
        END_EVENT = N'sqlserver.lock_released',
        END_MATCHING_COLUMNS = N'resource_0, resource_1, resource_2, transaction_id, database_id',
        RESPOND_TO_MEMORY_PRESSURE = 1
)
WITH
(
    MAX_MEMORY = 8192 KB,
    MAX_DISPATCH_LATENCY = 15 SECONDS
);
```

To start the event session, execute the following statement:

```sql
ALTER EVENT SESSION pair_matching_lock_acquired_released
ON SERVER
STATE = START;
```

Start a transaction that updates the `T1` table, but don't commit it or roll it back. This ensures that there are acquired but not released locks.

```sql
BEGIN TRANSACTION;
UPDATE T1
    SET id = id + 1;
```

Examine the output from each target of the `pair_matching_lock_acquired_released` event session in SSMS.

The `event_counter` target has the following output, showing that one lock remains not released. However, this target doesn't show any details this lock.

```output
package_name   event_name      count
------------   ----------      -----
sqlserver      lock_acquired   4
sqlserver      lock_released   3
```

The `pair_matching` target has the following output, truncated for brevity. As suggested by the `event_counter` output, we do indeed see the one row for the unpaired `lock_acquired` event, with more details about the event.

```output
package_name  event_name    timestamp                     associated_object_id  database_id  database_name
------------  ------------  ---------                     -------------         -----------  -------------
sqlserver    lock_acquired   2025-10-01 20:06:07.1890000  1029578706            2            tempdb
```

Roll back the transaction.

```sql
ROLLBACK;
```

If you add an action to an event collected by the `pair_matching` target, the action data is collected as well. For example, you can include the T-SQL text provided by the `sqlserver.sql_text` action with the event. In this example, it would collect the query that acquired the lock.

## etw_classic_sync_target target

In SQL Server, Extended Events can interoperate with Event Tracing for Windows (ETW) to monitor system activity. For more information, see:

- [Event Tracing for Windows target](<../event_tracing_for_windows_target.md>)
- [Monitor System Activity Using Extended Events](<../monitor_system_activity_using_extended_events.md>)

This ETW target processes the data it receives synchronously.

## Related content

- [Extended Events overview](<../extended_events/_index.md>)
- [Quickstart: Extended Events](<../quick_start_extended_events_in_sql_server/_index.md>)
- [Extended Events in Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/xevent-db-diff-from-svr)
