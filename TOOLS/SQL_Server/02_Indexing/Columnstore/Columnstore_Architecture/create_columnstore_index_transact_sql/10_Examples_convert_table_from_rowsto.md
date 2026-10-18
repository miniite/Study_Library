---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/10_Examples_convert_table_from_rowsto"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE COLUMNSTORE INDEX (Transact-SQL) - Examples: convert table from rowstore to columnstore

[← Metadata](<09_Metadata.md>) · [Examples for nonclustered columnstore indexes →](<11_Examples_for_nonclustered_columnst.md>) · section 10/12 of [CREATE COLUMNSTORE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/12)** - CREATE COLUMNSTORE INDEX converts a rowstore table to a clustered columnstore index, or creates a nonclustered columnstore index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### A. Convert a heap to a clustered columnstore index

This example creates a table as a heap, and then converts it to a clustered columnstore index named `cci_Simple`. The creation of the clustered columnstore index changes the storage for the entire table from rowstore to columnstore.

```sql
CREATE TABLE dbo.SimpleTable
(
    ProductKey INT NOT NULL,
    OrderDateKey INT NOT NULL,
    DueDateKey INT NOT NULL,
    ShipDateKey INT NOT NULL
);
GO

CREATE CLUSTERED COLUMNSTORE INDEX cci_Simple
    ON dbo.SimpleTable;
GO
```

### B. Convert a clustered index to a clustered columnstore index with the same name

This example creates a table with clustered index, and then demonstrates the syntax of converting the clustered index to a clustered columnstore index. The creation of the clustered columnstore index changes the storage for the entire table from rowstore to columnstore.

```sql
CREATE TABLE dbo.SimpleTable2
(
    ProductKey INT NOT NULL,
    OrderDateKey INT NOT NULL,
    DueDateKey INT NOT NULL,
    ShipDateKey INT NOT NULL
);
GO

CREATE CLUSTERED INDEX cl_simple
    ON dbo.SimpleTable2(ProductKey);
GO

CREATE CLUSTERED COLUMNSTORE INDEX cl_simple
    ON dbo.SimpleTable2 WITH (DROP_EXISTING = ON);
GO
```

### C. Handle nonclustered indexes when converting a rowstore table to a columnstore index

This example shows how to handle nonclustered indexes when you convert a rowstore table to a columnstore index. Beginning with SQL Server 2016 (13.x), no special action is required. SQL Server automatically defines and rebuilds the nonclustered indexes on the new, clustered columnstore index.

If you want to drop the nonclustered indexes, use the DROP INDEX statement before creating the columnstore index. The DROP EXISTING option only drops the clustered index that is being converted. It doesn't drop the nonclustered indexes.

In SQL Server 2012 (11.x) and SQL Server 2014 (12.x), you can't create a nonclustered index on a columnstore index.

```sql
--Create the table for use with this example.
CREATE TABLE dbo.SimpleTable
(
    ProductKey INT NOT NULL,
    OrderDateKey INT NOT NULL,
    DueDateKey INT NOT NULL,
    ShipDateKey INT NOT NULL
);
GO

--Create two nonclustered indexes for use with this example
CREATE INDEX nc1_simple ON dbo.SimpleTable(OrderDateKey);
CREATE INDEX nc2_simple ON dbo.SimpleTable(DueDateKey);
GO
```

Only for SQL Server 2012 (11.x) and SQL Server 2014 (12.x), you must drop the nonclustered indexes in order to create the columnstore index.

```sql
DROP INDEX dbo.SimpleTable.nc1_simple;
DROP INDEX dbo.SimpleTable.nc2_simple;

--Convert the rowstore table to a columnstore index.
CREATE CLUSTERED COLUMNSTORE INDEX cci_simple
    ON dbo.SimpleTable;
GO
```

### D. Convert a large fact table from rowstore to columnstore

This example explains how to convert a large fact table from a rowstore table to a columnstore table.

1. Create a small table to use in this example.

   ```sql
   --Create a rowstore table with a clustered index and a nonclustered index.
   CREATE TABLE dbo.MyFactTable
   (
       ProductKey INT NOT NULL,
       OrderDateKey INT NOT NULL,
       DueDateKey INT NOT NULL,
       ShipDateKey INT NOT NULL INDEX IDX_CL_MyFactTable CLUSTERED (ProductKey)
   );

   --Add a nonclustered index.
   CREATE INDEX my_index
       ON dbo.MyFactTable(ProductKey, OrderDateKey);
   ```

1. Drop all nonclustered indexes from the rowstore table. You might want to [script out the indexes to re-create them later](https://learn.microsoft.com/en-us/ssms/tutorials/scripting-ssms#script-a-database-by-using-the-generate-scripts-option).

   ```sql
   --Drop all nonclustered indexes
   DROP INDEX my_index
       ON dbo.MyFactTable;
   ```

1. Convert the rowstore table to a columnstore table with a clustered columnstore index.

   First, look up the name of the existing clustered rowstore index. In Step 1, we set the name of the index to `IDX_CL_MyFactTable`. If the index name wasn't specified, it was given an automatically generated unique index name. You can retrieve the automatically generated name with the following sample query:

   ```sql
   SELECT i.object_id,
          i.name,
          t.object_id,
          t.name
   FROM sys.indexes AS i
        INNER JOIN sys.tables AS t
            ON i.object_id = t.object_id
   WHERE i.type_desc = 'CLUSTERED'
         AND t.name = 'MyFactTable';
   ```

   Option 1: Drop the existing clustered index `IDX_CL_MyFactTable`, and convert `MyFactTable` to columnstore. Change the name of the new clustered columnstore index.

   ```sql
   --Drop the clustered rowstore index.
   DROP INDEX [IDX_CL_MyFactTable]
       ON dbo.MyFactTable;
   GO

   --Create a new clustered columnstore index with the name MyCCI.
   CREATE CLUSTERED COLUMNSTORE INDEX IDX_CCL_MyFactTable
       ON dbo.MyFactTable;
   GO
   ```

   Option 2: Convert to columnstore, and reuse the existing rowstore clustered index name.

   ```sql
   --Create the clustered columnstore index,
   --replacing the existing rowstore clustered index of the same name
   CREATE CLUSTERED COLUMNSTORE INDEX [IDX_CL_MyFactTable]
       ON dbo.MyFactTable WITH (DROP_EXISTING = ON);
   ```

### E. Convert a columnstore table to a rowstore table with a clustered index

To convert a columnstore table to a rowstore table with a clustered index, use the `CREATE INDEX` statement with the `DROP_EXISTING` option.

```sql
CREATE CLUSTERED INDEX [IDX_CL_MyFactTable]
    ON dbo.[MyFactTable](ProductKey) WITH (DROP_EXISTING = ON);
```

### F. Convert a columnstore table to a rowstore heap

To convert a columnstore table to a rowstore heap, drop the clustered columnstore index. This isn't typically recommended, but can some have narrow uses. For more information about heaps, see [Heaps (tables without clustered indexes)](<../../../../01_Architecture_and_Storage/Heaps_and_Forwarded_Records/heaps_tables_without_clustered_indexes/_index.md>).

```sql
DROP INDEX [IDX_CL_MyFactTable]
    ON dbo.[MyFactTable];
```

<a id="g-defragment-by-rebuilding-the-entire-clustered-columnstore-index"></a>

### G. Defragment by reorganizing the columnstore index

There are two ways to maintain the clustered columnstore index, and both methods achieved the same results: 

- Starting with SQL Server 2016 (13.x), use `ALTER INDEX...REORGANIZE` instead of `REBUILD`. For more information, see [Columnstore index rowgroup](<../columnstore_indexes_overview/01_What_is_a_columnstore_index.md#rowgroup>).
- In previous versions of SQL Server, you can use `CREATE CLUSTERED COLUMNSTORE INDEX` with `DROP_EXISTING=ON`, or [ALTER INDEX](<../../../Index_DDL_Reference/alter_index_transact_sql/_index.md>) and the `REBUILD` option.

Start by determining the clustered columnstore index name in `MyFactTable`.

```sql
SELECT i.object_id,
       i.name,
       t.object_id,
       t.name
FROM sys.indexes AS i
     INNER JOIN sys.tables AS t
         ON i.object_id = t.object_id
WHERE i.type_desc = 'CLUSTERED COLUMNSTORE'
      AND t.name = 'MyFactTable';
```

Remove fragmentation by performing a REORGANIZE on the columnstore index.

```sql
--Rebuild the entire index by using ALTER INDEX and the REBUILD option.
ALTER INDEX IDX_CL_MyFactTable
    ON dbo.[MyFactTable] REORGANIZE;
```

<a id="nonclustered"></a>
