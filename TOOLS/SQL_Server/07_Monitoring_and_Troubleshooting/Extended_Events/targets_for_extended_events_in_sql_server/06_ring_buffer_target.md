---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/targets_for_extended_events_in_sql_server/06_ring_buffer_target"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Extended Events targets - ring_buffer target

[← event_file target - sys.fn_xe_file_target_read_file() function](<05_event_file_target_sys_fn_xe_file_t.md>) · [event_stream target →](<07_event_stream_target.md>) · section 6/10 of [Extended Events targets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - This article explains different targets for Extended Events sessions. Learn about target abilities in gathering and reporting data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/targets-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `ring_buffer` target is useful quickly starting an event session and collecting event data in memory only. When the available memory in the ring buffer is used by events, the older events are discarded. When you stop the event session, all session output to the `ring_buffer` target is also discarded.

You consume data from a `ring_buffer` target by converting it to XML, as shown in the following example. During this conversion, any data that doesn't fit into a 4-MB XML document is omitted. Therefore, even if you capture more events in the ring buffer by using larger `MAX_MEMORY` values (or by leaving this parameter at its default value), you might not be able to consume all of them because of the 4-MB limit on the XML document size, considering the overhead of XML markup and Unicode strings.

You know that the contents of the ring buffer are omitted during conversion to XML if the `truncated` attribute in the XML document is set to `1`, for example:

```xml
<RingBufferTarget truncated="1" processingTime="0" totalEventsProcessed="284" eventCount="284" droppedCount="0" memoryUsed="64139">
```

> **Tip**
> When adding a `ring_buffer` target, set its `MAX_MEMORY` parameter to 1,024 KB or less. Using larger values might increase memory consumption unnecessarily.
>
> By default, `MAX_MEMORY` for a `ring_buffer` target isn't limited in SQL Server, and is limited to 32 MB in Azure SQL Database, Azure SQL Managed Instance, and SQL database in Fabric.

<a id="create-event-session-with-a-ring_buffer-target"></a>

### Create an event session with a ring_buffer target

Here's an example of creating an event session with a `ring_buffer` target to collect the `lock_acquired` events, limiting the total number of events in the ring buffer to 100. In this example, the `MAX_MEMORY` parameter appears twice: once to set the `ring_buffer` target memory to 1,024 KB, and once to set the event session buffer memory to 2 MB.

To use this example in Azure SQL Database or SQL database in Fabric, replace `ON SERVER` with `ON DATABASE`.

```sql
CREATE EVENT SESSION ring_buffer_lock_acquired
ON SERVER
ADD EVENT sqlserver.lock_acquired
ADD TARGET package0.ring_buffer
(
SET MAX_EVENTS_LIMIT = 100,
    MAX_MEMORY = 1024
)
WITH
(
    MAX_MEMORY = 2 MB,
    MAX_DISPATCH_LATENCY = 3 SECONDS
);
```

To start the event session, execute the following statement:

```sql
ALTER EVENT SESSION ring_buffer_lock_acquired
ON SERVER
STATE = START;
```

<a id="view-event-session-data-in-a-ring_buffer-target"></a>

To view the collected event data in the ring buffer in SSMS, expand the session node and select the `package0.ping_buffer` target. The data is displayed in XML.

To see event data from a `ring_buffer` target in a relational rowset while the session is active, you use [XQuery](https://learn.microsoft.com/en-us/sql/xquery/xquery-language-reference-sql-server) expressions to convert XML to relational data. For example:

```sql
;WITH
/* An XML document representing memory buffer contents */
RingBuffer AS
(
    SELECT CAST (xst.target_data AS XML) AS TargetData
    FROM sys.dm_xe_session_targets AS xst
         INNER JOIN sys.dm_xe_sessions AS xs
             ON xst.event_session_address = xs.address
    WHERE xs.name = N'ring_buffer_lock_acquired'
),
/* A row for each event in the buffer, represented as an XML fragment */
EventNode AS
(
    SELECT CAST (NodeData.query('.') AS XML) AS EventInfo
    FROM RingBuffer AS rb
    CROSS APPLY rb.TargetData.nodes('/RingBufferTarget/event') AS n(NodeData)
)

/* A relational rowset formed by using the XQuery value method */
SELECT EventInfo.value('(event/@timestamp)[1]','datetimeoffset') AS timestamp,
       EventInfo.value('(event/@name)[1]','sysname') AS event_name,
       EventInfo.value('(event/data/value)[1]','nvarchar(max)') AS sql_batch_text
FROM EventNode
ORDER BY timestamp DESC;
```
