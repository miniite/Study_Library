---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events/selects_and_joins_from_system_views_for_exten/02_Dynamic_management_views_DMVs"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/Extended_Events"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SELECTs and JOINs From System Views for Extended Events - Dynamic management views (DMVs)

[← Catalog views](<01_Catalog_views.md>) · [Dynamic management views (DMVs) - SELECT all available items sorted by type →](<03_Dynamic_management_views_DMVs_SELE.md>) · section 2/9 of [SELECTs and JOINs From System Views for Extended Events](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - There are system views of Extended Events, and how to query them, with many examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/extended-events/selects-and-joins-from-system-views-for-extended-events-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides several Transact-SQL `SELECT` statements which each serve a specific useful business purpose. Further, the SELECTs demonstrate how you can `JOIN` the DMVs together for any new uses you want.

Reference documentation of the DMVs is available at [Extended Events Dynamic Management Views](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-objects/extended-events-dynamic-management-views)
<a id="section_C_1_list_packages"></a>
<a id="C_1_list_of_all_packages"></a>

All the objects you can use in area of extended events come from packages which are loaded into the system. This section lists all the packages and their descriptions.

```sql
SELECT  --C.1
        p.name         AS [Package],
        p.description  AS [Package-Description]
    FROM
        sys.dm_xe_packages  AS p
    ORDER BY
        p.name;
```

#### Output

Here is the list of packages.

| Package        |Package-Description|
|---|---|
| `filestream` |     Extended events for SQL Server FILESTREAM and FileTable |
| `package0` |    Default package. Contains all standard types, maps, compare operators, actions and targets |
| `qds` |   Extended events for Query Store |
| `SecAudit` |  Security Audit Events |
| `sqlclr` | Extended events for `SQL CLR` |
| `sqlos` | Extended events for SQL Operating System |
| `SQLSatellite` |  Extended events for SQL Server Machine Learning Services |
| `sqlserver` |   Extended events for Microsoft SQL Server |
| `sqlsni` |    Extended events for Microsoft SQL Server |
| `ucs` |    Extended events for Unified Communications Stack |
| `XtpCompile` |    Extended events for the XTP Compile |
| `XtpEngine` |    Extended events for the XTP Engine |
| `XtpRuntime` |    Extended events for the XTP Runtime |

*Definitions of the preceding initialisms:*

- `clr` = Common Language Runtime of .NET
- `qds` = Query Data Store
- `sni` = Server Network Interface
- `ucs` = Unified Communications Stack
- `xtp` = Extreme Transaction Processing

<a id="section_C_2_count_object_type"></a>
<a id="C_2_count_of_every_object_type"></a>

<a id="section_C_3_select_all_available_objects"></a>
<a id="select_all_available_items_sorted_by_type"></a>
