---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/faster_temp_table_and_table_variable_by_using/01_A_Basics_of_memory_optimized_table"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Faster temp table and table variable by using memory optimization - A. Basics of memory-optimized table variables

[← overview](<_index.md>) · [B. Scenario: Replace global temp table →](<02_B_Scenario_Replace_global_temp_tab.md>) · section 1/7 of [Faster temp table and table variable by using memory optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn about converting temporary tables, table variables, or table-valued parameters to memory-optimized tables and table variables to improve performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A memory-optimized table variable provides great efficiency by using the same memory-optimized algorithm and data structures that are used by memory-optimized tables. The efficiency is maximized when the table variable is accessed from within a natively compiled module.

A memory-optimized table variable:

- Is stored only in memory, and has no component on disk.
- Involves no IO activity.
- Involves no `tempdb` utilization or contention.
- Can be passed into a stored proc as a table-valued parameter (TVP).
- Must have at least one index, either hash or nonclustered.
  - For a hash index, the bucket count should ideally be 1-2 times the number of expected unique index keys, but overestimating bucket count is usually fine (up to 10X). For more information, see [Indexes on Memory-Optimized Tables](<../../../02_Indexing/Memory_Optimized_Indexes/indexes_for_memory_optimized_tables/_index.md>).

### Object types

In-Memory OLTP provides the following objects that can be used for memory-optimizing temp tables and table variables:

- Memory-optimized tables
  - Durability = SCHEMA_ONLY
- Memory-optimized table variables
  - Must be declared in two steps (rather than inline):
    - `CREATE TYPE my_type AS TABLE ...;` , then
    - `DECLARE @mytablevariable my_type;`.
