---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_what_s_new/05_SQL_Server_2014_12_x"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What's new in columnstore indexes - SQL Server 2014 (12.x)

[← SQL Server 2016 (13.x)](<04_SQL_Server_2016_13_x.md>) · [SQL Server 2012 (11.x) →](<06_SQL_Server_2012_11_x.md>) · section 5/7 of [What's new in columnstore indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - This article explains features by version and the latest new features of SQL Server columnstore indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server 2014 (12.x) introduced the clustered columnstore index as the primary storage format. This allowed regular loads as well as update, delete, and insert operations.

- The table can use a clustered columnstore index as the primary table storage. No other indexes are allowed on the table, but the clustered columnstore index is updateable so you can perform regular loads and make changes to individual rows.
- The nonclustered columnstore index continues to have the same functionality as in SQL Server 2012 (11.x) except for additional operators that can now be executed in batch mode. It's still not updateable except by rebuilding, and by using partition switching. The nonclustered columnstore index is supported on disk-based tables only, and not on in-memory tables.
- The clustered and nonclustered columnstore index has an archival compression option that further compresses the data. The archival option is useful for reducing the data size both in memory and on disk, but does slow query performance. It works well for data that is accessed infrequently.
- The clustered columnstore index and the nonclustered columnstore index function in a very similar way; they use the same columnar storage format, same query processing engine, and the same set of dynamic management views. The difference is primary versus secondary index types, and the nonclustered columnstore index is read-only.
- These operators run in batch mode for multi-threaded queries: scan, filter, project, join, group by, and union all.
