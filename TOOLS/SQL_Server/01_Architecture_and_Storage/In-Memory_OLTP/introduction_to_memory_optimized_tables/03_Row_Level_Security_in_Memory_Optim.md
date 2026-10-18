---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/introduction_to_memory_optimized_tables/03_Row_Level_Security_in_Memory_Optim"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Introduction to Memory-Optimized Tables - Row-Level Security in Memory-Optimized Tables

[← Performance and Scalability](<02_Performance_and_Scalability.md>) · [overview ↑](<_index.md>) · section 3/3 of [Introduction to Memory-Optimized Tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about memory-optimized tables, which are durable and support transactions that are atomic, consistent, isolated, and durable.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/introduction-to-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Row-Level Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security) is supported in memory-optimized tables. Applying Row-Level Security policies to memory-optimized tables is essentially the same as disk-based tables, except that the inline table-valued functions used as security predicates must be natively compiled (created using the WITH NATIVE_COMPILATION option). For details, see the [Cross-Feature Compatibility](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security#Limitations) section in the [Row-Level Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security) topic.  
  
 Various built-in security functions that are essential to row-level security are available for memory-optimized tables. For details, see [Built-in Functions in Natively Compiled Modules](<../supported_features_for_natively_compiled_t_sq/_index.md>).  
  
 **EXECUTE AS CALLER** - All native modules now support and use EXECUTE AS CALLER by default, even if the hint isn't specified. This is because it is expected that all row-level security predicate functions use EXECUTE AS CALLER so that the function, and any built-in functions used within it, are evaluated in the context of the calling user.   
EXECUTE AS CALLER has a small (approximately10%) performance hit caused by permission checks on the caller. If the module specifies EXECUTE AS OWNER or EXECUTE AS SELF explicitly, these permission checks and their associated performance cost is avoided. However, using either of these options together with the mentioned built-in functions incurs a higher performance hit due to the necessary context-switching.

## Scenarios

For a brief discussion of typical scenarios where In-Memory OLTP can improve performance, see [In-Memory OLTP](<../overview_and_usage_scenarios/_index.md>).

## Related content

- [In-Memory OLTP overview and usage scenarios](<../overview_and_usage_scenarios/_index.md>)
