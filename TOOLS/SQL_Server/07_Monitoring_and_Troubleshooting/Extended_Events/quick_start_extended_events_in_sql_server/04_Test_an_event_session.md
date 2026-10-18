---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/quick_start_extended_events_in_sql_server/04_Test_an_event_session"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Extended Events - Test an event session

[← Create an event session using T-SQL](<03_Create_an_event_session_using_T_SQ.md>) · [Display event session data in SSMS →](<05_Display_event_session_data_in_SSMS.md>) · section 4/8 of [Quickstart: Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - This quickstart helps you use Extended Events, a lightweight performance monitoring system, to collect data to monitor and troubleshoot problems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Test your event session with these steps:

1. In Object Explorer, right-click your event session node, and then select **Start Session**.
1. While connected to the same server (or the same database in Azure SQL Database) where you created the event session, run the following `SELECT...HAVING` statement a couple of times. Consider changing the value in the `HAVING` clause for each run, toggling between 2 and 3. This enables you to see the differences in the results.
1. Right-click your session node, and select **Stop Session**.
1. Read the next subsection about [how to SELECT and view the results](#select-the-full-results-xml-37).

```sql
SELECT c.name,
    COUNT(*) AS [Count-Per-Column-Repeated-Name]
FROM sys.syscolumns AS c
INNER JOIN sys.sysobjects AS o
    ON o.id = c.id
WHERE o.type = 'V'
    AND c.name LIKE '%event%'
GROUP BY c.name
HAVING Count(*) >= 3 --2     -- Try both values during session.
ORDER BY c.name;
```

For completeness, here's the example output from the preceding `SELECT...HAVING`.

```output
/* Approximate output, 6 rows, all HAVING Count >= 3:
name                   Count-Per-Column-Repeated-Name
---------------------  ------------------------------
event_group_type       4
event_group_type_desc  4
event_session_address  5
event_session_id       5
is_trigger_event       4
trace_event_id         3
*/
```

<a id="select-the-full-results-xml-37"></a>

### View event session data as XML

In a query window in SSMS, run the following `SELECT` statement to see the event data captured by your session. Each row represents one event occurrence. The `CAST(... AS xml)` changes the data type of the column from **nvarchar** to **xml**. This lets you select the column value, to open it in a new window for easier reading.

> **Note**
> The `event_file` target always inserts a numeric part in the `xel` file name. Before you can run the following query, you must copy the actual full name of the `xel` file that includes this numeric part, and paste it into the `SELECT` statement. In the following example, the numeric part is `_0_131085363367310000`.

```sql
SELECT object_name,
    file_name,
    file_offset,
    event_data,
    'CLICK_NEXT_CELL_TO_BROWSE_XML RESULTS!' AS [CLICK_NEXT_CELL_TO_BROWSE_XML_RESULTS],
    CAST(event_data AS XML) AS [event_data_XML]
-- TODO: In the SSMS results grid, click this XML cell
FROM sys.fn_xe_file_target_read_file(
    'C:\Temp\YourSession_Target_0_131085363367310000.xel', NULL, NULL, NULL
);
```

This query provides two ways to view the full results of any given event row:

- Run the `SELECT` in SSMS, and then select a cell in the `event_data_XML` column.

- Copy the XML string from a cell in the `event_data` column. Paste into any text editor like Notepad, and save the file with extension `xml`. Then open the file in a browser or an editor capable of displaying XML data.

#### Event data in XML

Next we see part of the results, which are in XML format. The following XML is edited for brevity. `<data name="row_count">` displays a value of `6`, which matches our six result rows displayed earlier. And we can see the whole `SELECT` statement.

```xml
<event name="sql_statement_completed" package="sqlserver" timestamp="2016-05-24T04:06:08.997Z">
  <data name="duration">
    <value>111021</value>
  </data>
  <data name="cpu_time">
    <value>109000</value>
  </data>
  <data name="physical_reads">
    <value>0</value>
  </data>
  <data name="last_row_count">
    <value>6</value>
  </data>
  <data name="offset">
    <value>0</value>
  </data>
  <data name="offset_end">
    <value>584</value>
  </data>
  <data name="statement">
    <value>SELECT c.name,
            COUNT(*) AS [Count-Per-Column-Repeated-Name]
        FROM sys.syscolumns AS c
        INNER JOIN sys.sysobjects AS o
            ON o.id = c.id
        WHERE o.type = 'V'
            AND c.name LIKE '%event%'
        GROUP BY c.name
        HAVING Count(*) >= 3 --2     -- Try both values during session.
    ORDER BY c.name;</value>
      </data>
</event>
```
