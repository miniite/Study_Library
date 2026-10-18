---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/selects_and_joins_from_system_views_for_exten/04_Dynamic_management_views_DMVs_Data"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SELECTs and JOINs From System Views for Extended Events - Dynamic management views (DMVs) - Data fields available for your event

[← Dynamic management views (DMVs) - SELECT all available items sorted by type](<03_Dynamic_management_views_DMVs_SELE.md>) · [Dynamic management views (DMVs) - sys.dm_xe_map_values and event fields →](<05_Dynamic_management_views_DMVs_sys.md>) · section 4/9 of [SELECTs and JOINs From System Views for Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - There are system views of Extended Events, and how to query them, with many examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following `SELECT` returns all the data fields that are particular to your event type.

- Note the `WHERE` clause item: `column_type = 'data'`.
- Also, you would need to edit the `WHERE` clause value for `o.name =`.

```sql
SELECT  -- C.4
        p.name         AS [Package],
        c.object_name  AS [Event],
        c.name         AS [Column-for-Predicate-Data],
        c.description  AS [Column-Description]
    FROM
              sys.dm_xe_object_columns  AS c
        JOIN  sys.dm_xe_objects         AS o

            ON  o.name = c.object_name

        JOIN  sys.dm_xe_packages        AS p

            ON  p.guid = o.package_guid
    WHERE
        c.column_type = 'data'
        AND
        o.object_type = 'event'
        AND
        o.name        = '\<EVENT-NAME-HERE!>'  --'lock_deadlock'
    ORDER BY
        [Package],
        [Event],
        [Column-for-Predicate-Data];
```

#### Output

The following rows were returned by the preceding `SELECT`, `WHERE o.name = 'lock_deadlock'`:

- Each row represents an optional filter for the `sqlserver.lock_deadlock` event.
- The `Column-Description` column is omitted from the following display. Its value is often `NULL`.
- This is actual output, except for the omitted Description column which is often `NULL`.
- These rows are `WHERE object_type = 'lock_deadlock'`.

|Package|  Event| Column-for-Predicate-Data|
|---|---|---|
| `sqlserver` | `lock_deadlock` |   `associated_object_id`|
| `sqlserver` | `lock_deadlock` |  `database_id`|
| `sqlserver` | `lock_deadlock` |  `database_name`|
| `sqlserver` | `lock_deadlock` |   `deadlock_id`|
| `sqlserver` | `lock_deadlock` |   `duration`|
| `sqlserver` | `lock_deadlock` |   `lockspace_nest_id`|
| `sqlserver` | `lock_deadlock` |   `lockspace_sub_id`|
| `sqlserver` | `lock_deadlock` |   `lockspace_workspace_id`|
| `sqlserver` | `lock_deadlock` |   `mode`|
| `sqlserver` | `lock_deadlock` |   `object_id`|
| `sqlserver` | `lock_deadlock` |   `owner_type`|
| `sqlserver` | `lock_deadlock` |   `resource_0`|
| `sqlserver` | `lock_deadlock` |  `resource_1`|
| `sqlserver` | `lock_deadlock` |   `resource_2`|
| `sqlserver` | `lock_deadlock` |   `resource_description`|
| `sqlserver` | `lock_deadlock` |   `resource_type`|
| `sqlserver` | `lock_deadlock` |   `transaction_id`|

<a id="section_C_5_map_values_fields"></a>
<a id="c5-sysdm_xe_map_values-and-event-fields"></a>
