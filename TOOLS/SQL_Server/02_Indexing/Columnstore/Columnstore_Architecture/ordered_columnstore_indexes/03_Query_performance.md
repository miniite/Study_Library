---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/ordered_columnstore_indexes/03_Query_performance"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance tuning with ordered columnstore indexes - Query performance

[← Reduce segment overlap and improve query performance](<02_Reduce_segment_overlap_and_improve.md>) · [Examples →](<04_Examples.md>) · section 3/5 of [Performance tuning with ordered columnstore indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn more about how ordered columnstore indexes can benefit query performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The performance gain from an ordered columnstore index depends on the query patterns, the size of data, the number of overlapping segments, and the compute resources available for query execution.

Queries with the following patterns typically run faster with ordered columnstore indexes:

- Queries that have equality, inequality, or range predicates.
- Queries where the predicate columns and the ordered CCI columns are the same.

In the following example, table `T1` has a clustered columnstore index with `Col_C`, `Col_B`, and `Col_A` as ordered columns.

```sql
CREATE CLUSTERED COLUMNSTORE INDEX OrderedCCI
ON T1
ORDER (Col_C, Col_B, Col_A);
```

Query 1 benefits from the ordered columnstore index more than queries 2 and 3, because query 1 references all the ordered columns in its predicate.

```sql
-- query 1
SELECT *
FROM T1
WHERE Col_C = 'c'
      AND Col_B = 'b'
      AND Col_A = 'a';

-- query 2
SELECT *
FROM T1
WHERE Col_B = 'b'
      AND Col_A = 'a';

-- query 3
SELECT *
FROM T1
WHERE Col_A = 'a'
      AND Col_C = 'c';
```

## Data load performance

The performance of a data load into a table with an ordered columnstore index is similar to a partitioned table. Loading data can take longer than with a non-ordered columnstore index because of the data sorting operation, but queries can run faster afterwards.

### Add new data or update existing data

The new data resulting from a DML batch or a bulk load operation on a table with an ordered columnstore index is sorted within that batch only. There's no global sorting that includes existing data in the table because compressed rowgroups in a columnstore index are immutable.

To reduce segment overlap after inserting new data or updating existing data, rebuild the columnstore index.
