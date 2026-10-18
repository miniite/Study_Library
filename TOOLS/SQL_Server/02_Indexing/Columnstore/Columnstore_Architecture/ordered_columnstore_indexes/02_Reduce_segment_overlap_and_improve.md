---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/ordered_columnstore_indexes/02_Reduce_segment_overlap_and_improve"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance tuning with ordered columnstore indexes - Reduce segment overlap and improve query performance

[← Ordered vs. non-ordered columnstore index](<01_Ordered_vs_non_ordered_columnstore.md>) · [Query performance →](<03_Query_performance.md>) · section 2/5 of [Performance tuning with ordered columnstore indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn more about how ordered columnstore indexes can benefit query performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you build an ordered columnstore index, the Database Engine sorts the data on a best-effort basis. Depending on the available memory, the data size, the degree of parallelism, the index type (clustered vs. nonclustered), and the type of index build (offline vs. online), the order in a column in a columnstore index might be full with no segment overlap, or partial with some segment overlap. When there are fewer overlapping segments, a query that can take advantage of column order runs faster.

> **Tip**
> Even if the order in a column of a columnstore index is partial, segments can still be eliminated (skipped). A full order isn't required to gain performance benefits if a partial order avoids many segment overlaps.

The following table describes the resulting order type when you create or rebuild an ordered columnstore index, depending on the index build options.

| Prerequisites | Order type |
| --- | --- |
| `ONLINE = ON` and `MAXDOP = 1` | Full |
| `ONLINE = OFF`, `MAXDOP = 1`, and the data to sort fully fits in the query workspace memory | Full |
| All other cases | Partial |

In the first case when both `ONLINE = ON` and `MAXDOP = 1`, the sort isn't limited by the query workspace memory because an online build of an ordered columnstore index uses the `tempdb` database to spill the data that doesn't fit in memory. This approach can make the index build process slower due to the additional `tempdb` I/O, and requires sufficient free space in `tempdb`. However, because the index build is performed online, queries can continue using the existing index while the new ordered index is being built.

Similarly, with an offline rebuild of a partitioned columnstore index, the rebuild is done one partition at a time. Other partitions remain available for queries.

When `MAXDOP` is greater than 1, each thread used for ordered columnstore index build works on a subset of data and sorts it locally. There's no global sorting across data sorted by different threads. Using parallel threads can reduce the time to create the index, but it results in more overlapping segments than when using a single thread.

You can create or rebuild ordered columnstore indexes online only in some SQL platforms and SQL Server versions. For more information, see [Feature summary for product releases](<../columnstore_indexes_what_s_new/01_Feature_summary_for_product_releas.md#feature-summary-for-product-releases>).

In SQL Server, online index operations aren't available in all editions. For a list of features supported by the editions in SQL Server, see [Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025). For more information, see [Perform index operations online](<../../../Index_Maintenance/perform_index_operations_online.md>).

For certain data types and encodings, the [sys.column_store_segments](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-column-store-segments-transact-sql) system view can help you find the number of segment overlaps. A [sample script](https://github.com/microsoft/sql-server-samples/blob/master/samples/features/columnstore/ordered-columnstore/order-quality.sql) based on this view determines the order quality for eligible columns of all columnstore indexes in the current database.
