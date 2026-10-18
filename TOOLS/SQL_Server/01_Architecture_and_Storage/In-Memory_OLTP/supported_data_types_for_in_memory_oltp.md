---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/supported_data_types_for_in_memory_oltp"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-data-types-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supported data types for In-Memory OLTP

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-data-types-for-in-memory-oltp)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about data types that are unsupported for the In-Memory OLTP features memory-optimized tables and natively compiled T-SQL modules.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-data-types-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/supported-data-types-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

This article lists the data types that are unsupported for the In-Memory OLTP features of:

- Memory-optimized tables
- Natively compiled Transact-SQL (T-SQL) modules

## Unsupported data types

The following data types aren't supported:

- [datetimeoffset](https://learn.microsoft.com/en-us/sql/t-sql/data-types/datetimeoffset-transact-sql)
- [geography](https://learn.microsoft.com/en-us/sql/t-sql/spatial-geography/spatial-types-geography)
- [geometry](https://learn.microsoft.com/en-us/sql/t-sql/spatial-geometry/spatial-types-geometry-transact-sql)
- [hierarchyid](https://learn.microsoft.com/en-us/sql/t-sql/data-types/hierarchyid-data-type-method-reference)
- [json](https://learn.microsoft.com/en-us/sql/t-sql/data-types/json-data-type)
- [rowversion](https://learn.microsoft.com/en-us/sql/t-sql/data-types/rowversion-transact-sql)
- [sql_variant](https://learn.microsoft.com/en-us/sql/t-sql/data-types/sql-variant-transact-sql)
- [vector](https://learn.microsoft.com/en-us/sql/t-sql/data-types/vector-data-type)
- [xml](https://learn.microsoft.com/en-us/sql/t-sql/xml/xml-transact-sql)
- User-defined types

## Notable supported data types

In-Memory OLTP features support most data types. The following list is worth noting explicitly:

| String and binary types | For more information |
| --- | --- |
| **binary** and **varbinary** | [binary and varbinary](https://learn.microsoft.com/en-us/sql/t-sql/data-types/binary-and-varbinary-transact-sql) |
| **char** and **varchar** | [char and varchar](https://learn.microsoft.com/en-us/sql/t-sql/data-types/char-and-varchar-transact-sql) |
| **nchar** and **nvarchar** | [nchar and nvarchar](https://learn.microsoft.com/en-us/sql/t-sql/data-types/nchar-and-nvarchar-transact-sql) |

For the preceding string and binary data types, starting with SQL Server 2016 (13.x):

- An individual memory-optimized table can also have several long columns such as **nvarchar(4000)**, even though their lengths would add to more than the physical row size of 8,060 bytes.

- A memory-optimized table can have max length string and binary columns of data types such as **varchar(max)**.

### Identify LOBs and other columns that are off-row

In SQL Server 2016 (13.x) and later versions, memory-optimized tables support [off-row columns](<table_and_row_size_in_memory_optimized_tables/_index.md>), which allow a single table row to be larger than 8,060 bytes. The following Transact-SQL `SELECT` statement reports all columns that are off-row, for memory-optimized tables:

- All index key columns are stored in-row.
  - Nonunique index keys can include nullable columns on memory-optimized tables.
  - Indexes can be declared as `UNIQUE` on a memory-optimized table.
- All LOB columns are stored off-row.
- A `max_length` of `-1` indicates a large object (LOB) column.

```sql
SELECT OBJECT_NAME(m.object_id) AS [table],
       c.name AS [column],
       c.max_length
FROM sys.memory_optimized_tables_internal_attributes AS m
     INNER JOIN sys.columns AS c
         ON m.object_id = c.object_id
        AND m.minor_id = c.column_id
WHERE m.type = 5;
```

### Other data types

| Other types | For more information |
| --- | --- |
| **table** types | [Faster temp table and table variable by using memory optimization](<faster_temp_table_and_table_variable_by_using/_index.md>) |

## Related content

- [Transact-SQL Support for In-Memory OLTP](<transact_sql_support_for_in_memory_oltp.md>)
- [Implementing SQL_VARIANT in a Memory-Optimized Table](<implementing_sql_variant_in_a_memory_optimize.md>)
- [Table and row size in memory-optimized tables](<table_and_row_size_in_memory_optimized_tables/_index.md>)
