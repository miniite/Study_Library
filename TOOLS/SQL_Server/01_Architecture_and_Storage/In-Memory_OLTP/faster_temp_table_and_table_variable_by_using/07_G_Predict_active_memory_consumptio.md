---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/faster_temp_table_and_table_variable_by_using/07_G_Predict_active_memory_consumptio"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Faster temp table and table variable by using memory optimization - G. Predict active memory consumption

[← F. Quick test to prove speed improvement](<06_F_Quick_test_to_prove_speed_improv.md>) · [overview ↑](<_index.md>) · section 7/7 of [Faster temp table and table variable by using memory optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn about converting temporary tables, table variables, or table-valued parameters to memory-optimized tables and table variables to improve performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can learn to predict the active memory needs of your memory-optimized tables with the following resources:

- [Estimate Memory Requirements for Memory-Optimized Tables](<../estimate_memory_requirements_for_memory_optim/_index.md>)
- [Table and row size in memory-optimized tables](<../table_and_row_size_in_memory_optimized_tables/_index.md>)

For larger table variables, nonclustered indexes use more memory than they do for memory-optimized *tables*. The larger the row count and the index key, the more the difference increases.

If the memory-optimized table variable is accessed only with one exact key value per access, a hash index might be a better choice than a nonclustered index. However, if you can't estimate the appropriate BUCKET_COUNT, a NONCLUSTERED index is a good second choice.

## Related content

- [Sample database for in-memory OLTP](<../sample_database_for_in_memory_oltp/_index.md>)
- [Defining Durability for Memory-Optimized Objects](<../defining_durability_for_memory_optimized_obje.md>)
- [Cumulative Update to eliminate chance of improper Out Of Memory errors, announced in blog September 2017](https://support.microsoft.com/help/4025208/fix-memory-leak-occurs-when-you-use-memory-optimized-tables-in-microso)
- [KB3177312 - SQL Server 2016 build versions](https://learn.microsoft.com/en-us/troubleshoot/sql/releases/sqlserver-2016/build-versions)
