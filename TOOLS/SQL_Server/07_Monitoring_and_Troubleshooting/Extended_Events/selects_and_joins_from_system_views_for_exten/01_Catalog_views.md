---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/selects_and_joins_from_system_views_for_exten/01_Catalog_views"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SELECTs and JOINs From System Views for Extended Events - Catalog views

[← overview](<_index.md>) · [Dynamic management views (DMVs) →](<02_Dynamic_management_views_DMVs.md>) · section 1/9 of [SELECTs and JOINs From System Views for Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - There are system views of Extended Events, and how to query them, with many examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For the purposes of this page, [create an Extended Events session with SSMS](#create-session-in-sql-server-management-studio-ssms) or [with T-SQL](#create-event-session-in-t-sql). Install the latest version of [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/ssms/install/install).  

<a id="section_B_1_SSMS_UI_perspective"></a>
<a id="b_1_SSMS_UI_perspective"></a>

### Create session in SQL Server Management Studio (SSMS)

In SSMS, in its **Object Explorer**, you can start the **New Session** dialog by expanding **Management** > **Extended Events**, and then right-click **Sessions** > **New Session**.

In the large **New Session** dialog, in its first section labeled **General**, we see the option has been selected to **Start the event session at server startup**.

![Screenshot from SSMS of the New Session > General, Start the event session at server startup.](<../../../_media/extended_events_startup_2fec5d.png>)

Next on the **Events** section, we see the `lock_deadlock` event was chosen. For that event, we see that three **Actions** have been selected. This means the **Configure** button was selected, which becomes gray after being selected.

![Screenshot from SSMS of the New Session > Events, Global Fields (Actions).](<../../../_media/extended_events_actions_global_496df1.png>)

<a id="resource_type_PAGE_cat_view"></a>

Next, still on the **Events** > **Configure** section, we see that **resource_type** has been set to `PAGE`. This means that event data will not be sent from the event engine to the target if the **resource_type** value is anything other than `PAGE`.

We see additional predicate filters for the database name and for a counter.

![Screenshot from SSMS of the New Session > Events, Filter Predicate Fields (Actions).](<../../../_media/extended_events_predicate_62f448.png>)

Next on the **Data Storage** section, we see the **event_file** has been chosen as a target. Further, we see that the **Enable file roleover** option has been selected.

![Screenshot from SSMS of the New Session > Data Storage, eventfile_enablefileroleover.](<../../../_media/extended_events_target_event_file_69c871.png>)

Finally, on the **Advanced** section, we see that the **Maximum dispatch latency** value was reduced down to 4 seconds.

![Screenshot from SSMS of the New Session > Advanced, Maximum dispatch latency.](<../../../_media/extended_events_latency_fa7dad.png>)

<a id="section_B_2_TSQL_perspective"></a>
<a id="b2-transact-sql-perspective"></a>

### Create event session in T-SQL

Regardless of how an event session definition is created, from SSMS the session can be reversed engineered into a perfectly matching Transact-SQL script. You can examine the preceding **New Session** screenshots and compare their visible specifications to the clauses in the following generated T-SQL `CREATE EVENT SESSION` script.

To reverse engineer an event session, in the **Object Explorer** you can right-click your session node, and then choose **Script Session as** > `CREATE` to** > **Clipboard**.

```sql
CREATE EVENT SESSION [event_session_test3]
    ON SERVER  -- Or, if on Azure SQL Database, ON DATABASE.

    ADD EVENT sqlserver.lock_deadlock
    (
        SET
            collect_database_name = (1)
        ACTION
        (
            package0.collect_system_time,
            package0.event_sequence,
            sqlserver.client_hostname
        )
        WHERE
        (
            [database_name]           = N'InMemTest2'
            AND [package0].[counter] <= (16)
            AND [resource_type]       = (6)
        )
    )

    ADD TARGET package0.event_file
    (
        SET
            filename           = N'c:\temp\\event_session_test3_EF.xel',
            max_file_size      = (20),
            max_rollover_files = (2)
    )

    WITH
    (
        MAX_MEMORY            = 4096 KB,
        EVENT_RETENTION_MODE  = ALLOW_SINGLE_EVENT_LOSS,
        MAX_DISPATCH_LATENCY  = 4 SECONDS,
        MAX_EVENT_SIZE        = 0 KB,
        MEMORY_PARTITION_MODE = NONE,
        TRACK_CAUSALITY       = OFF,
        STARTUP_STATE         = ON
    );
```
<a id="section_B_3_Catalog_view_S_J_UNION"></a>
<a id="B_3_Catalog_view_S_J_UNION"></a>

### Catalog view SELECT JOIN UNION

The following T-SQL `SELECT` statement is long only because it UNIONs several small SELECTs together. Any of the small SELECTs can be run on its own. The small SELECTs show how the various system cataloging views should be JOINed together.

```sql
SELECT
        s.name        AS [Session-Name],
        '1_EVENT'     AS [Clause-Type],
        'Event-Name'  AS [Parameter-Name],
        e.name        AS [Parameter-Value]
    FROM
              sys.server_event_sessions         AS s
        JOIN  sys.server_event_session_events   AS e

            ON  e.event_session_id = s.event_session_id
    WHERE
        s.name = 'event_session_test3'

UNION ALL
SELECT
        s.name         AS [Session-Name],
        '2_EVENT_SET'  AS [Clause-Type],
        f.name         AS [Parameter-Name],
        f.value        AS [Parameter-Value]
    FROM
              sys.server_event_sessions         AS s
        JOIN  sys.server_event_session_events   AS e

            ON  e.event_session_id = s.event_session_id

        JOIN  sys.server_event_session_fields   As f

            ON  f.event_session_id = s.event_session_id
            AND f.object_id        = e.event_id
    WHERE
        s.name = 'event_session_test3'

UNION ALL
SELECT
        s.name              AS [Session-Name],
        '3_EVENT_ACTION'    AS [Clause-Type],

        a.package + '.' + a.name
                            AS [Parameter-Name],

        '(Not_Applicable)'  AS [Parameter-Value]
    FROM
              sys.server_event_sessions         AS s
        JOIN  sys.server_event_session_events   AS e

            ON  e.event_session_id = s.event_session_id

        JOIN  sys.server_event_session_actions  As a

            ON  a.event_session_id = s.event_session_id
            AND a.event_id         = e.event_id
    WHERE
        s.name = 'event_session_test3'

UNION ALL
SELECT
        s.name                AS [Session-Name],
        '4_EVENT_PREDICATES'  AS [Clause-Type],
        e.predicate           AS [Parameter-Name],
        '(Not_Applicable)'    AS [Parameter-Value]
    FROM
              sys.server_event_sessions         AS s
        JOIN  sys.server_event_session_events   AS e

            ON  e.event_session_id = s.event_session_id
    WHERE
        s.name = 'event_session_test3'

UNION ALL
SELECT
        s.name              AS [Session-Name],
        '5_TARGET'          AS [Clause-Type],
        t.name              AS [Parameter-Name],
        '(Not_Applicable)'  AS [Parameter-Value]
    FROM
              sys.server_event_sessions         AS s
        JOIN  sys.server_event_session_targets  AS t

            ON  t.event_session_id = s.event_session_id
    WHERE
        s.name = 'event_session_test3'

UNION ALL
SELECT
        s.name          AS [Session-Name],
        '6_TARGET_SET'  AS [Clause-Type],
        f.name          AS [Parameter-Name],
        f.value         AS [Parameter-Value]
    FROM
              sys.server_event_sessions         AS s
        JOIN  sys.server_event_session_targets  AS t

            ON  t.event_session_id = s.event_session_id

        JOIN  sys.server_event_session_fields   As f

            ON  f.event_session_id = s.event_session_id
            AND f.object_id        = t.target_id
    WHERE
        s.name = 'event_session_test3'

UNION ALL
SELECT
        s.name               AS [Session-Name],
        '7_WITH_MAX_MEMORY'  AS [Clause-Type],
        'max_memory'         AS [Parameter-Name],
        s.max_memory         AS [Parameter-Value]
    FROM
              sys.server_event_sessions  AS s
    WHERE
        s.name = 'event_session_test3'

UNION ALL
SELECT
        s.name                  AS [Session-Name],
        '7_WITH_STARTUP_STATE'  AS [Clause-Type],
        'startup_state'         AS [Parameter-Name],
        s.startup_state         AS [Parameter-Value]
    FROM
              sys.server_event_sessions  AS s
    WHERE
        s.name = 'event_session_test3'

ORDER BY
    [Session-Name],
    [Clause-Type],
    [Parameter-Name]
;
```

#### Output

The following table shows the output from running the preceding `SELECT JOIN UNION`. The output parameter names and values map to what is plainly visible in the preceding `CREATE EVENT SESSION` statement.

| Session-Name | Clause-Type | Parameter-Name | Parameter-Value |
|---|---|---|---|
| `event_session_test3` | 1_EVENT |                Event-Name |                       lock_deadlock |
| `event_session_test3` |  2_EVENT_SET |             collect_database_name |            1 |
| `event_session_test3` |  3_EVENT_ACTION |          sqlserver.client_hostname |       (Not_Applicable) |
| `event_session_test3` |  3_EVENT_ACTION |         sqlserver.collect_system_time |   (Not_Applicable) |
| `event_session_test3` |  3_EVENT_ACTION |         sqlserver.event_sequence |        (Not_Applicable) |
| `event_session_test3` |  4_EVENT_PREDICATES |     (\[sqlserver\].\[equal_i_sql_unicode_string\]\(\[database_name\],N'InMemTest2'\) `AND` \[package0\].\[counter\]<=\(16\)\) |   (Not_Applicable) |
| `event_session_test3` |  5_TARGET |               event_file |                      (Not_Applicable) |
| `event_session_test3` |  6_TARGET_SET |           filename  |                       c:\temp\\event_session_test3_EF.xel |
| `event_session_test3` |  6_TARGET_SET |           max_file_size |                   20 |
| `event_session_test3` |  6_TARGET_SET |           max_rollover_files |              2 |
| `event_session_test3` |  7_WITH_MAX_MEMORY |      max_memory |                      4096 |
| `event_session_test3` |  7_WITH_STARTUP_STATE |   startup_state |                   1 |

This completes the section on catalog views.

<a id="section_C_DMVs"></a>
<a id="c-dynamic-management-views-dmvs"></a>
