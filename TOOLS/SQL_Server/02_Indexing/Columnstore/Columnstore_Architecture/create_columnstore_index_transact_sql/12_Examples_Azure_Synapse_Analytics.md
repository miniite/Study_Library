---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/12_Examples_Azure_Synapse_Analytics"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE COLUMNSTORE INDEX (Transact-SQL) - Examples: Azure Synapse Analytics

[← Examples for nonclustered columnstore indexes](<11_Examples_for_nonclustered_columnst.md>) · [overview ↑](<_index.md>) · section 12/12 of [CREATE COLUMNSTORE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/12)** - CREATE COLUMNSTORE INDEX converts a rowstore table to a clustered columnstore index, or creates a nonclustered columnstore index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Change a clustered index to a clustered columnstore index

By using the `CREATE CLUSTERED COLUMNSTORE INDEX` statement with `DROP_EXISTING = ON`, you can:

- Change a clustered index into a clustered columnstore index.

- Rebuild a clustered columnstore index.

This example creates the `xDimProduct` table as a rowstore table with a clustered index. Then the example uses `CREATE CLUSTERED COLUMNSTORE INDEX` to change the table from a rowstore table to a columnstore table.

```sql
-- Uses AdventureWorks
IF EXISTS (SELECT name
           FROM sys.tables
           WHERE name = N'xDimProduct'
                 AND object_id = OBJECT_ID(N'xDimProduct'))
    DROP TABLE xDimProduct;

--Create a distributed table with a clustered index.
CREATE TABLE xDimProduct
(
    ProductKey,
    ProductAlternateKey,
    ProductSubcategoryKey
)
WITH (DISTRIBUTION = HASH(ProductKey), CLUSTERED INDEX(ProductKey)) AS
SELECT ProductKey,
       ProductAlternateKey,
       ProductSubcategoryKey
FROM DimProduct;
```

Look up the name of the clustered index automatically created for the new table in the system metadata, using `sys.indexes`. For example:

```sql
SELECT i.object_id,
       i.name,
       t.object_id,
       t.name,
       i.type_desc
FROM sys.indexes AS i
     INNER JOIN sys.tables AS t
         ON i.object_id = t.object_id
WHERE i.type_desc = 'CLUSTERED'
      AND t.name = 'xdimProduct';
```

Now, you can choose to:

1. Drop the existing clustered columnstore index with an automatically created name, then create a new clustered columnstore index with a user-defined name.
1. Drop and replace the existing index with a clustered columnstore index, keeping the same system-generated name, such as `ClusteredIndex_1bd8af8797f7453182903cc68df48541`.

For example:

```sql
--1. DROP the existing clustered columnstore index with an automatically-created name, for example:
DROP INDEX ClusteredIndex_1bd8af8797f7453182903cc68df48541
    ON xdimProduct;
GO

CREATE CLUSTERED COLUMNSTORE INDEX [<new_index_name>]
    ON xdimProduct;
GO

--Or,
--2. Change the existing clustered index to a clustered columnstore index with the same name.
CREATE CLUSTERED COLUMNSTORE INDEX [ClusteredIndex_1bd8af8797f7453182903cc68df48541]
    ON xdimProduct WITH (DROP_EXISTING = ON);
GO
```

### B. Rebuild a clustered columnstore index

Building on the previous example, this example uses `CREATE CLUSTERED COLUMNSTORE INDEX` to rebuild the existing clustered columnstore index, called `cci_xDimProduct`.

```sql
--Rebuild the existing clustered columnstore index.
CREATE CLUSTERED COLUMNSTORE INDEX cci_xDimProduct
    ON xdimProduct WITH (DROP_EXISTING = ON);
```

### C. Change the name of a clustered columnstore index

To change the name of a clustered columnstore index, drop the existing clustered columnstore index, and then re-create the index with a new name.

We recommend that you limit this operation to a small or empty table. It takes a long time to drop a large, clustered columnstore index, and rebuild with a different name.

This example references the `cci_xDimProduct` clustered columnstore index from the previous example. This example drops the `cci_xDimProduct` clustered columnstore index, and then re-creates the clustered columnstore index with the name `mycci_xDimProduct`.

```sql
--For illustration purposes, drop the clustered columnstore index.
--The table continues to be distributed, but changes to a heap.
DROP INDEX cci_xdimProduct
    ON xDimProduct;

--Create a clustered index with a new name, mycci_xDimProduct.
CREATE CLUSTERED COLUMNSTORE INDEX mycci_xDimProduct
    ON xdimProduct WITH (DROP_EXISTING = OFF);
```

### D. Convert a columnstore table to a rowstore table with a clustered index

There might be a situation for which you want to drop a clustered columnstore index, and create a clustered index. When you drop a clustered columnstore index, the table is changed to the rowstore format. This example converts a columnstore table to a rowstore table with a clustered index with the same name. None of the data is lost. All data goes to the rowstore table, and the listed columns become the key columns in the clustered index.

```sql
--Drop the clustered columnstore index and create a clustered rowstore index.
--All of the columns are stored in the rowstore clustered index.
--The columns listed are the included columns in the index.
CREATE CLUSTERED INDEX cci_xDimProduct
    ON xdimProduct(ProductKey, ProductAlternateKey, ProductSubcategoryKey, WeightUnitMeasureCode) WITH (DROP_EXISTING = ON);
```

### E. Convert a columnstore table back to a rowstore heap

Use [DROP INDEX](<../../../Index_DDL_Reference/drop_index_transact_sql/_index.md>) to drop the clustered columnstore index, and convert the table to a rowstore heap. This example converts the `cci_xDimProduct` table to a rowstore heap. The table continues to be distributed, but is stored as a heap.

```sql
--Drop the clustered columnstore index. The table continues to be distributed, but changes to a heap.
DROP INDEX cci_xdimProduct
    ON xdimProduct;
```

### F. Create an ordered clustered columnstore index on a table with no index

An unordered columnstore index covers all columns by default, without needing to specify a column list. An ordered columnstore index allows you to specify the order of the column segments. The list doesn't need to include all columns.

For more information, see [Performance tuning with ordered columnstore indexes](<../ordered_columnstore_indexes/_index.md>).

```sql
CREATE CLUSTERED COLUMNSTORE INDEX cci
    ON Sales.OrderLines ORDER(SHIPDATE);
```

### G. Convert a clustered columnstore index to an ordered clustered columnstore index

```sql
CREATE CLUSTERED COLUMNSTORE INDEX cci
    ON Sales.OrderLines ORDER(SHIPDATE) WITH (DROP_EXISTING = ON);
```

<a id="h-add-a-column-to-the-ordering-of-an-ordered-clustered-columnstore-index"></a>

### H. Add an ordered column to an ordered clustered columnstore index

You can specify a segment order for the columns in a columnstore index. The original ordered, clustered columnstore index was ordered on the `SHIPDATE` column only. The following example adds order for the segments of the `PRODUCTKEY` column. For ordered columnstore index availability, see [Columnstore indexes: Overview](<../columnstore_indexes_overview/04_Ordered_columnstore_indexes.md#ordered-columnstore-index-availability>).

```sql
CREATE CLUSTERED COLUMNSTORE INDEX cci
    ON Sales.OrderLines ORDER(SHIPDATE, PRODUCTKEY) WITH (DROP_EXISTING = ON);
```

## Related content

- [Columnstore indexes: overview](<../columnstore_indexes_overview/_index.md>)
- [What's new in columnstore indexes](<../columnstore_indexes_what_s_new/_index.md>)
- [Get started with columnstore indexes for real-time operational analytics](<../get_started_with_columnstore_for_real_time_op/_index.md>)
- [Columnstore indexes in data warehousing](<../columnstore_indexes_data_warehouse.md>)
- [Columnstore indexes - query performance](<../../Batch_Mode_Execution/columnstore_indexes_query_performance/_index.md>)
- [Columnstore indexes - design guidance](<../columnstore_indexes_design_guidance/_index.md>)
