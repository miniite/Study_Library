---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/columnstore_indexes_design_guidance/09_Use_optimizations_when_you_convert"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-design-guidance"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Columnstore indexes - design guidance - Use optimizations when you convert a rowstore table to a columnstore index

[← Choose the appropriate data compression method](<08_Choose_the_appropriate_data_compre.md>) · [overview ↑](<_index.md>) · section 9/9 of [Columnstore indexes - design guidance](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - High-level recommendations for designing columnstore indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-design-guidance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-design-guidance); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your data is already in a rowstore table, you can use [CREATE COLUMNSTORE INDEX](<../create_columnstore_index_transact_sql/_index.md>) to convert the table to a clustered columnstore index. There are a couple optimizations that will improve query performance after the table is converted, described next.

### Use MAXDOP to improve rowgroup quality

You can configure the maximum number of processors for converting a heap or clustered B-tree index to a columnstore index. To configure the processors, use the maximum degree of parallelism option (MAXDOP).

If you have large amounts of data, MAXDOP `1` might be too slow.  Increasing MAXDOP to `4` works fine. If this results in a few rowgroups that do not have the optimal number of rows, you can run [ALTER INDEX REORGANIZE](<../../../Index_DDL_Reference/alter_index_transact_sql/_index.md>) to merge them together in the background.

### Keep the sorted order of a B-tree index

Since the B-tree index already stores rows in a sorted order, preserving that order when the rows get compressed into the columnstore index can improve query performance.

The columnstore index does not sort the data, but it does use metadata to track the minimum and maximum values of each column segment in each rowgroup.  When scanning for a range of values, it can quickly compute when to skip the rowgroup. When the data is ordered, more rowgroups can be skipped.

To preserve the sorted order during conversion:

- Use [CREATE COLUMNSTORE INDEX](<../create_columnstore_index_transact_sql/_index.md>) with the DROP_EXISTING clause. This also preserves the name of the index. If you have scripts that already use the name of the rowstore index you don't need to update them.

    This example converts a clustered rowstore index on a table named `MyFactTable` to a clustered columnstore index. The index name, `ClusteredIndex_d473567f7ea04d7aafcac5364c241e09`, stays the same.

    ```sql
    CREATE CLUSTERED COLUMNSTORE INDEX ClusteredIndex_d473567f7ea04d7aafcac5364c241e09
    ON MyFactTable
    WITH (DROP_EXISTING = ON);
    ```

### Understand segment elimination

Each rowgroup contains one column segment for every column in the table. Each column segment is compressed together and stored on physical media.

There is metadata with each segment to allow for fast elimination of segments without reading them. Data type choices might have a significant impact on query performance based common filter predicates for queries on the columnstore index. For more information, see [segment elimination](<../../Batch_Mode_Execution/columnstore_indexes_query_performance/03_Segment_elimination.md#segment-elimination>).

## Related tasks

For a summary of common tasks for creating and maintaining columnstore indexes, see [Related tasks](<../columnstore_indexes_overview/06_Related_tasks.md#related-tasks>).

## Related content

- [What's new in columnstore indexes](<../columnstore_indexes_what_s_new/_index.md>)
- [Columnstore indexes in data warehousing](<../columnstore_indexes_data_warehouse.md>)
- [Columnstore indexes - query performance](<../../Batch_Mode_Execution/columnstore_indexes_query_performance/_index.md>)
