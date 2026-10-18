---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/ordered_columnstore_indexes/04_Examples"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Performance tuning with ordered columnstore indexes - Examples

[← Query performance](<03_Query_performance.md>) · [Related content →](<05_Related_content.md>) · section 4/5 of [Performance tuning with ordered columnstore indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn more about how ordered columnstore indexes can benefit query performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/ordered-columnstore-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Create an ordered columnstore index

Clustered ordered columnstore index:

```sql
CREATE CLUSTERED COLUMNSTORE INDEX OCCI
ON dbo.Table1
ORDER(Column1, Column2);
```

Nonclustered ordered columnstore index:

```sql
CREATE NONCLUSTERED COLUMNSTORE INDEX ONCCI
ON dbo.Table1(Column1, Column2, Column3)
ORDER(Column1, Column2);
```

### Check for ordered columns and order ordinal

```sql
SELECT OBJECT_SCHEMA_NAME(c.object_id) AS schema_name,
       OBJECT_NAME(c.object_id) AS table_name,
       c.name AS column_name,
       i.column_store_order_ordinal
FROM sys.index_columns AS i
     INNER JOIN sys.columns AS c
         ON i.object_id = c.object_id
        AND c.column_id = i.column_id
WHERE column_store_order_ordinal > 0;
```

### Add or remove order columns and rebuild an existing ordered columnstore index

Clustered ordered columnstore index:

```sql
CREATE CLUSTERED COLUMNSTORE INDEX OCCI
ON dbo.Table1
ORDER(Column1, Column2)
WITH (DROP_EXISTING = ON);
```

Nonclustered ordered columnstore index:

```sql
CREATE NONCLUSTERED COLUMNSTORE INDEX ONCCI
ON dbo.Table1(Column1, Column2, Column3)
ORDER(Column1, Column2)
WITH (DROP_EXISTING = ON);
```

<a id="create-an-ordered-clustered-columnstore-index-online-with-full-sort-on-a-heap-table"></a>

### Create an ordered clustered columnstore index online with full order on a heap table

```sql
CREATE CLUSTERED COLUMNSTORE INDEX OCCI
ON dbo.Table1
ORDER(Column1)
WITH (ONLINE = ON, MAXDOP = 1);
```

<a id="rebuild-an-ordered-clustered-columnstore-index-online-with-full-sort"></a>

### Rebuild an ordered clustered columnstore index online with full order

```sql
CREATE CLUSTERED COLUMNSTORE INDEX OCCI
ON dbo.Table1
ORDER(Column1)
WITH (DROP_EXISTING = ON, ONLINE = ON, MAXDOP = 1);
```
