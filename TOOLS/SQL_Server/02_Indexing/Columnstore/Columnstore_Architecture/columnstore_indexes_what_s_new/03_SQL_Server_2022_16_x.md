---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_what_s_new/03_SQL_Server_2022_16_x"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What's new in columnstore indexes - SQL Server 2022 (16.x)

[← SQL Server 2025 (17.x)](<02_SQL_Server_2025_17_x.md>) · [SQL Server 2016 (13.x) →](<04_SQL_Server_2016_13_x.md>) · section 3/7 of [What's new in columnstore indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - This article explains features by version and the latest new features of SQL Server columnstore indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-what-s-new); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server 2022 (16.x) added these features:

- Ordered clustered columnstore indexes improve performance for queries based on ordered column predicates. Ordered columnstore indexes can improve performance by skipping segments of data altogether. This can drastically reduce IO needed to complete queries on columnstore data. For more information, see [segment elimination](<../../Batch_Mode_Execution/columnstore_indexes_query_performance/03_Segment_elimination.md#segment-elimination>). For more information, see [CREATE COLUMNSTORE INDEX](<../create_columnstore_index_transact_sql/03_Arguments_CREATE_CLUSTERED_COLUMNS.md#order-for-clustered-columnstore>) and [Performance tuning with ordered columnstore indexes](<../ordered_columnstore_indexes/_index.md>).
- Predicate pushdown with clustered columnstore rowgroup elimination of strings uses boundary values to optimize string searches. All columnstore indexes benefit from enhanced segment elimination by data type. Starting with SQL Server 2022 (16.x), these segment elimination capabilities extend to string, binary, and GUID data types, and the **datetimeoffset** data type for scale greater than two. Previously, columnstore segment elimination applied only to numeric, date, and time data types, and the **datetimeoffset** data type with scale less than or equal to two. After upgrading to a version of SQL Server that supports string min/max segment elimination (SQL Server 2022 (16.x) and later versions), the columnstore index doesn't benefit from this feature until it's rebuilt using `ALTER INDEX REBUILD` or `CREATE INDEX WITH (DROP_EXISTING = ON)`.
- Columnstore rowgroup elimination for the prefix of `LIKE` predicates, for example `column LIKE 'string%'`. Segment elimination isn't supported for non-prefix use of `LIKE` such as `column LIKE '%string'`.
- For more information on added features, see [What's new in SQL Server 2022](https://learn.microsoft.com/en-us/sql/sql-server/what-s-new-in-sql-server-2022).

## SQL Server 2019 (15.x)

SQL Server 2019 (15.x) adds these new features:

### Functional

Starting with SQL Server 2019 (15.x), the tuple mover is helped by a background merge task that automatically compresses smaller *open* delta rowgroups that have existed for some time as determined by an internal threshold, or merges *compressed* rowgroups from where a large number of rows has been deleted. Previously, an index reorganize operation was needed to merge rowgroups with partially deleted data. This improves the columnstore index quality over time.

## SQL Server 2017 (14.x)

SQL Server 2017 (14.x) adds these new features.

### Functional

- SQL Server 2017 (14.x) supports nonpersisted computed columns in clustered columnstore indexes. Persisted computed columns aren't supported in clustered columnstore indexes. You can't create a nonclustered columnstore index on a computed column.
