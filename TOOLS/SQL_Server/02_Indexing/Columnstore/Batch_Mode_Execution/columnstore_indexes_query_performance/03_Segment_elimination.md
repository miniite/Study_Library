---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Batch_Mode_Execution/columnstore_indexes_query_performance/03_Segment_elimination"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Batch_Mode_Execution"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes - query performance - Segment elimination

[← Columnstore performance explained](<02_Columnstore_performance_explained.md>) · [Related content →](<04_Related_content.md>) · section 3/4 of [Columnstore indexes - query performance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Columnstore index query performance recommendations for achieving the fast query performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data type choices might have a significant impact on query performance based common filter predicates for queries on the columnstore index.

In columnstore data, row groups are made up of column segments. There is metadata with each segment to allow for fast elimination of segments without reading them. This segment elimination applies to numeric, date, and time data types, and the **datetimeoffset** data type with scale less than or equal to two. Beginning in SQL Server 2022 (16.x), segment elimination capabilities extend to string, binary, guid data types, and the **datetimeoffset** data type for scale greater than two.

After upgrading to a version of SQL Server that supports string min/max segment elimination (SQL Server 2022 (16.x) and later), the columnstore index doesn't benefit from this feature until it is rebuilt using a `ALTER INDEX REBUILD` or `CREATE INDEX WITH (DROP_EXISTING = ON)`.

Segment elimination doesn't apply to LOB data types, such as the (max) data type lengths.

Currently, only SQL Server 2022 (16.x) and later supports clustered columnstore rowgroup elimination for the prefix of `LIKE` predicates, for example `column LIKE 'string%'`. Segment elimination isn't supported for non-prefix use of `LIKE`, such as `column LIKE '%string'`.

[Ordered columnstore indexes](<../../Columnstore_Architecture/columnstore_indexes_overview/04_Ordered_columnstore_indexes.md#ordered-columnstore-indexes>) also benefit from segment elimination, especially for string columns. In ordered columnstore indexes, segment elimination on the first column in the index key is most effective, because it is sorted. Performance gains due to segment elimination on other columns in the table is less predictable. For more on ordered columnstore indexes, see [Use an ordered columnstore index for large data warehouse tables](<../../Columnstore_Architecture/columnstore_indexes_design_guidance/04_Use_an_ordered_columnstore_index_f.md#use-an-ordered-columnstore-index-for-large-data-warehouse-tables>). For ordered columnstore index availability, see [Ordered column index availability](<../../Columnstore_Architecture/columnstore_indexes_overview/04_Ordered_columnstore_indexes.md#ordered-columnstore-index-availability>).

Using the query connection option [SET STATISTICS IO](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-statistics-io-transact-sql), you can view segment elimination in action. Look for output such as the following to indicate that segment elimination has occurred. Row groups are made up of column segments, so this might indicate segment elimination. The following `SET STATISTICS IO` output example of a query, roughly 83% data was skipped by the query:

```output
...
Table 'FactResellerSalesPartCategoryFull'. Segment reads 16, segment skipped 83.
...
```
