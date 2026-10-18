---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/table_and_row_size_in_memory_optimized_tables/03_Example_Table_and_row_size_computa"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table and row size in memory-optimized tables - Example: Table and row size computation

[← Compute row body size](<02_Compute_row_body_size.md>) · [overview ↑](<_index.md>) · section 3/3 of [Table and row size in memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about table and row size for memory-optimized tables. You can create a table with multiple large and LOB columns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For hash indexes, the actual bucket count is rounded up to the nearest power of 2. For example, if the specified `bucket_count` is 100000, the actual bucket count for the index is 131072.

Consider an Orders table with the following definition:

```sql
CREATE TABLE dbo.Orders (
    OrderID INT NOT NULL PRIMARY KEY NONCLUSTERED,
    CustomerID INT NOT NULL INDEX IX_CustomerID HASH WITH (BUCKET_COUNT = 10000),
    OrderDate DATETIME NOT NULL,
    OrderDescription NVARCHAR(1000)
)
WITH (MEMORY_OPTIMIZED = ON);
GO
```

This table has one hash index and a nonclustered index (the primary key). It also has three fixed-length columns and one variable-length column, with one of the columns being nullable (`OrderDescription`). Let's assume the `Orders` table has 8,379 rows, and the average length of the values in the `OrderDescription` column is 78 characters.

To determine the table size, first determine the size of the indexes. The `bucket_count` for both indexes is specified as 10000. This is rounded up to the nearest power of 2: 16384. Therefore, the total size of the indexes for the `Orders` table is:

```output
8 * 16384 = 131072 bytes
```

What remains is the table data size, which is:

```output
<row size> * <row count> = <row size> * 8379
```

(The example table has 8,379 rows.) Now, we have:

```output
<row size> = <row header size> + <actual row body size>
<row header size> = 24 + 8 * <number of indices> = 24 + 8 * 1 = 32 bytes
```

Next, let's calculate `<actual row body size>`:

- Shallow type columns:

  ```output
  SUM(<size of shallow types>) = 4 <int> + 4 <int> + 8 <datetime> = 16
  ```

- Shallow column padding is 0, as the total shallow column size is even.

- Offset array for deep type columns:

  ```output
  2 + 2 * <number of deep type columns> = 2 + 2 * 1 = 4
  ```

- `NULL` array = 1

- `NULL` array padding = 1, as the `NULL` array size is odd and there's a deep type column.

- Padding

  - 8 is the largest alignment requirement
  - Size so far is 16 + 0 + 4 + 1 + 1 = 22
  - Nearest multiple of 8 is 24
  - Total padding is 24 - 22 = 2 bytes

- There are no fixed-length deep type columns (Fixed-length deep type columns: 0.).

- The actual size of deep type column is 2 * 78 = 156. The single deep type column `OrderDescription` has type `nvarchar`.

```output
<actual row body size> = 24 + 156 = 180 bytes
```

To complete the calculation:

```output
<row size> = 32 + 180 = 212 bytes
<table size> = 8 * 16384 + 212 * 8379 = 131072 + 1776348 = 1907420
```

Total table size in memory is thus approximately 2 megabytes. This doesn't account for potential overhead incurred by memory allocation, and any row versioning required for the transactions accessing this table.

The actual memory allocated for and used by this table and its indexes can be obtained through the following query:

```sql
SELECT * FROM sys.dm_db_xtp_table_memory_stats
WHERE object_id = object_id('dbo.Orders');
```

## Off-row column limitations

Certain limitations and caveats to using off-row columns in a memory-optimized table are listed as follows:

- If there's a columnstore index on a memory-optimized table, then all the columns must fit in-row.
- All index key columns must be stored in-row. If an index key column doesn't fit in-row, adding the index fails.
- Caveats on [altering a memory-optimized table with off-row columns](<../altering_memory_optimized_tables.md>).
- For LOBs, the size limitation mirrors that of disk based tables (2-GB limit on LOB values).
- For optimal performance, we recommend that most columns should fit within 8,060 bytes.
- Off-row data can cause excessive memory and/or disk usage.

## Related content

- [Sample database for in-memory OLTP](<../sample_database_for_in_memory_oltp/_index.md>)
