---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/selects_and_joins_from_system_views_for_exten/07_Dynamic_management_views_DMVs_DMV"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SELECTs and JOINs From System Views for Extended Events - Dynamic management views (DMVs) - DMV SELECT casting target_data column to XML

[← Dynamic management views (DMVs) - Parameters for targets](<06_Dynamic_management_views_DMVs_Para.md>) · [Dynamic management views (DMVs) - SELECT from a function to retrieve event_file data from disk drive →](<08_Dynamic_management_views_DMVs_SELE.md>) · section 7/9 of [SELECTs and JOINs From System Views for Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - There are system views of Extended Events, and how to query them, with many examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This `DMV SELECT` returns data rows from the target of your active event session. The data is cast to XML, which makes its returned cell selectable for easy display in SSMS.

- If your event session is stopped, this `SELECT` will return zero rows.
- You would need to edit the `WHERE` clause value for `s.name = `.

```sql
SELECT  --C.7
        s.name,
        t.target_name,
        CAST(t.target_data AS XML)  AS [XML-Cast]
    FROM
              sys.dm_xe_session_targets  AS t
        JOIN  sys.dm_xe_sessions         AS s

            ON s.address = t.event_session_address
    WHERE
        s.name = '\<Your-Session-Name-Here!>';
```

#### Output, the only row, including its XML cell

Here is the only row that is output from the preceding `SELECT`. The column `XML-Cast` contains a string of XML that SSMS understands is XML. Therefore SSMS understands it should make the `XML-Cast` cell selectable.

For this run:

- The `s.name = ` value was set to an event session for the `checkpoint_begin` event.
- The target was a *ring_buffer*.

```XML
name                              target_name   XML-Cast
----                              -----------   --------
checkpoint_session_ring_buffer2   ring_buffer   <RingBufferTarget truncated="0" processingTime="0" totalEventsProcessed="2" eventCount="2" droppedCount="0" memoryUsed="104"><event name="checkpoint_begin" package="sqlserver" timestamp="2016-07-09T01:28:23.508Z"><data name="database_id"><type name="uint32" package="package0" /><value>5</value></data></event><event name="checkpoint_begin" package="sqlserver" timestamp="2016-07-09T01:28:26.975Z"><data name="database_id"><type name="uint32" package="package0" /><value>5</value></data></event></RingBufferTarget>
```

#### Output, XML displayed pretty when cell is selected

When the XML-Cast cell is selected, the following pretty display appears.

```xml
<RingBufferTarget truncated="0" processingTime="0" totalEventsProcessed="2" eventCount="2" droppedCount="0" memoryUsed="104">
  <event name="checkpoint_begin" package="sqlserver" timestamp="2016-07-09T01:28:23.508Z">
    <data name="database_id">
      <type name="uint32" package="package0" />
      <value>5</value>
    </data>
  </event>
  <event name="checkpoint_begin" package="sqlserver" timestamp="2016-07-09T01:28:26.975Z">
    <data name="database_id">
      <type name="uint32" package="package0" />
      <value>5</value>
    </data>
  </event>
</RingBufferTarget>
```

<a id="section_C_8_select_function_disk"></a>
<a id="c8-select-from-a-function-to-retrieve-event_file-data-from-disk-drive"></a>
