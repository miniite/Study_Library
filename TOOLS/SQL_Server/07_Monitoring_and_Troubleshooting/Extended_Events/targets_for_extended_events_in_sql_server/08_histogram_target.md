---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/targets_for_extended_events_in_sql_server/08_histogram_target"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events targets - histogram target

[← event_stream target](<07_event_stream_target.md>) · [event_counter target →](<09_event_counter_target.md>) · section 8/10 of [Extended Events targets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - This article explains different targets for Extended Events sessions. Learn about target abilities in gathering and reporting data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `histogram` target counts the number of event occurrences for distinct values in a field or action. For each distinct value, a separate count bucket is used. The `histogram` target processes the data it receives synchronously.

The `SOURCE_TYPE` parameter controls the behavior of the `histogram` target:

- `SOURCE_TYPE = 0`: collect data for an *event field*.
- `SOURCE_TYPE = 1`: collect data for an *action*. This is the default.

The default value of the `SLOTS` parameter is 256. If you assign another value, the value is rounded up to the next power of 2. For example, `SLOTS = 59` would be rounded up to 64. The maximum number of histogram slots for a `histogram` target is 16,384.

When using `histogram` as the target, you might sometimes see unexpected results. Some events might not appear in the expected slots, while other slots might show a higher than expected count of events. This can happen if a hash collision occurs when assigning events to slots. While this is rare, if a hash collision occurs, an event that should be counted in one slot is counted in another. For this reason, care should be taken assuming that an event didn't occur just because the count in a particular slot shows as zero.

As an example, consider the following scenario:

- You set up an Extended Events session, using `histogram` as the target and bucketizing events by `object_id`, to collect stored procedure execution statistics.
- You execute stored procedure `A`. Then, you execute stored procedure `B`.

If the hash function returns the same value for the `object_id` of both stored procedures, the histogram shows `A` being executed twice while `B` doesn't appear.

To mitigate this problem when the number of distinct values is relatively small, set the number of histogram slots higher than the square of expected distinct values. For example, if the `histogram` target has its `SOURCE` set to the `table_name` event field, and there are 20 tables in the database, then 20*20 = 400. The next power of 2 greater than 400 is 512, which is the recommended number of slots in this example.

Each `histogram` target accepts data from a single source (an event field or an action) and contains only one histogram. It isn't possible to add more than one target of the same type per event session. It's also not possible to have more than one source type per `histogram` target. Therefore, a new event session is required to track different actions or event fields in a separate `histogram` target.

### Create an event session with a histogram target

Here's an example of creating an event session with a `histogram` target.

To use this example in Azure SQL Database or SQL database in Fabric, replace `ON SERVER` with `ON DATABASE`.

```sql
CREATE EVENT SESSION histogram_lock_acquired
ON SERVER
ADD EVENT sqlserver.lock_acquired
(
    ACTION (sqlos.system_thread_id)
)
ADD TARGET package0.histogram
(
    SET FILTERING_EVENT_NAME = N'sqlserver.lock_acquired',
        SLOTS = 16,
        SOURCE = N'sqlos.system_thread_id',
        SOURCE_TYPE = 1
);
```

In the `ADD TARGET ... (SET ...)` clause, the target parameter `SOURCE_TYPE` is set to `1`, which means that the `histogram` target tracks an action.

The `ADD EVENT ... (ACTION ...)` clause adds the `sqlos.system_thread_id` action to the event. The `SOURCE` parameter is set to `sqlos.system_thread_id` to use the system thread ID collected by this action as the source of data for the `histogram` target. The `histogram` target in this example counts the number of `lock_acquired` events for each system thread that acquires locks while the session is active.

To start the event session, execute the following statement:

```sql
ALTER EVENT SESSION histogram_lock_acquired
ON SERVER
STATE = START;
```

To view the collected histogram data in SSMS, expand the session node and select the `package0.histogram` target. The data is displayed in a two-column grid. Each row represents a bucket of distinct values and a count of occurrences.

Here's how the data captured by the `histogram` target in this example might look. The values in the `value` column are `system_thread_id` values. For instance, a total of 236 locks were acquired by system thread 6540.

```output
value   count
-----   -----
 6540     236
 9308      91
 9668      74
10144      49
 5244      44
 2396      28
```

Here's an example of reading the data from a `histogram` target with T-SQL:

```sql
WITH histogram_target
AS (SELECT TRY_CAST (st.target_data AS XML) AS target_data
    FROM sys.dm_xe_sessions AS s
         INNER JOIN sys.dm_xe_session_targets AS st
             ON s.address = st.event_session_address
    WHERE s.name = 'event-session-name-placeholder'),
 histogram
AS (SELECT hb.slot.value('(@count)[1]', 'bigint') AS slot_count,
           hb.slot.value('(value/text())[1]', 'nvarchar(max)') AS slot_value
    FROM histogram_target AS ht
CROSS APPLY ht.target_data.nodes('/HistogramTarget/Slot') AS hb(slot))
SELECT slot_value,
       slot_count
FROM histogram;
```
