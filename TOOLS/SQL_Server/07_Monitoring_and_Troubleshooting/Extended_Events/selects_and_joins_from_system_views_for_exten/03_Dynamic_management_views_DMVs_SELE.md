---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/selects_and_joins_from_system_views_for_exten/03_Dynamic_management_views_DMVs_SELE"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SELECTs and JOINs From System Views for Extended Events - Dynamic management views (DMVs) - SELECT all available items sorted by type

[← Dynamic management views (DMVs)](<02_Dynamic_management_views_DMVs.md>) · [Dynamic management views (DMVs) - Data fields available for your event →](<04_Dynamic_management_views_DMVs_Data.md>) · section 3/9 of [SELECTs and JOINs From System Views for Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - There are system views of Extended Events, and how to query them, with many examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following `SELECT` returns one row for each object.

```sql
SELECT  --C.3
        o.object_type  AS [Type-of-Item],
        p.name         AS [Package],
        o.name         AS [Item],
        o.description  AS [Item-Description]
    FROM
             sys.dm_xe_objects  AS o
        JOIN sys.dm_xe_packages AS p  ON o.package_guid = p.guid
    WHERE
        o.object_type IN ('action' , 'target' , 'pred_source')
        AND
        (
            (o.capabilities & 1) = 0
            OR
            o.capabilities IS NULL
        )
    ORDER BY
        [Type-of-Item],
        [Package],
        [Item];
```

<a id="section_C_4_data_fields"></a>
<a id="C_4_data_fields_available_for_your_event"></a>
