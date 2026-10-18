---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/table_and_row_size_in_memory_optimized_tables/01_Compute_table_size"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Table and row size in memory-optimized tables - Compute table size

[← overview](<_index.md>) · [Compute row body size →](<02_Compute_row_body_size.md>) · section 1/3 of [Table and row size in memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn about table and row size for memory-optimized tables. You can create a table with multiple large and LOB columns.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/table-and-row-size-in-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The in-memory size of a table, in bytes, is computed as follows:

```output
<table size> = <size of index 1> + ... + <size of index n> + (<row size> * <row count>)
```

The size of a hash index is fixed at table creation time and depends on the actual bucket count. The `bucket_count` specified with the index definition is rounded up to the nearest power of 2 to obtain the *actual bucket count*. For example, if the specified `bucket_count` is 100000, the *actual bucket count* for the index is 131072.

```output
<hash index size> = 8 * <actual bucket count>
```

The size of a nonclustered index is in the order of `<row count> * <index key size>`.

The row size is computed by adding the header and the body:

```output
<row size> = <row header size> + <actual row body size>
<row header size> = 24 + 8 * <number of indexes>
```
