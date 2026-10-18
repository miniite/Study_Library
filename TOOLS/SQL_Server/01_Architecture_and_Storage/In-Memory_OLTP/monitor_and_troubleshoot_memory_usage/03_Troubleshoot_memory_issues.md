---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/monitor_and_troubleshoot_memory_usage/03_Troubleshoot_memory_issues"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/monitor-and-troubleshoot-memory-usage"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and troubleshoot memory usage with in-memory OLTP - Troubleshoot memory issues

[← 2. Monitor memory usage](<02_2_Monitor_memory_usage.md>) · [overview ↑](<_index.md>) · section 3/3 of [Monitor and troubleshoot memory usage with in-memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about monitoring and troubleshooting In-Memory OLTP memory usage, which has different patterns than disk-based tables in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/monitor-and-troubleshoot-memory-usage](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/monitor-and-troubleshoot-memory-usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Troubleshooting memory issues is a three-step process:  
  
1. Identify how much memory is being consumed by the objects in your database or instance. You can use a rich set of monitoring tools available for memory-optimized tables as described earlier. For example, see the sample queries on the DMVs `sys.dm_db_xtp_table_memory_stats` or `sys.dm_os_memory_clerks`.  
  
1. Determine how memory consumption is growing and how much head room you have left. By monitoring the memory consumption periodically, you can know how the memory use is growing. For example, if you have mapped the database to a named resource pool, you can monitor the performance counter Used Memory (KB) to see how memory usage is growing.  
  
1. Take action to mitigate the potential memory issues. For more information, see [Resolve Out Of Memory Issues](<../resolve_out_of_memory_issues/_index.md>).

## Related content

- [Bind a Database with Memory-Optimized Tables to a Resource Pool](<../bind_a_database_with_memory_optimized_tables/_index.md>)
- [Change MIN_MEMORY_PERCENT and MAX_MEMORY_PERCENT on an existing pool](<../bind_a_database_with_memory_optimized_tables/_index.md>)
