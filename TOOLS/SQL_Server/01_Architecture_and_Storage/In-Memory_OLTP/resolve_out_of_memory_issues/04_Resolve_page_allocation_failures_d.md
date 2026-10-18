---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/resolve_out_of_memory_issues/04_Resolve_page_allocation_failures_d"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resolve Out Of Memory issues - Resolve page allocation failures due to insufficient memory when sufficient memory is available

[← Resolve impact of low memory or OOM conditions on the workload](<03_Resolve_impact_of_low_memory_or_OO.md>) · [Best Practices using In-Memory OLTP in a VM environment →](<05_Best_Practices_using_In_Memory_OLT.md>) · section 4/5 of [Resolve Out Of Memory issues](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about out-of-memory situations in SQL Server In-Memory OLTP, how to restore and resolve impacts, resolve page allocation failures, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you get the error message, `Disallowing page allocations for database '*\<databaseName>*' due to insufficient memory in the resource pool '*\<resourcePoolName>*'. See 'https://go.microsoft.com/fwlink/?LinkId=330673' for more information.` in the error log when the available physical memory is sufficient to allocate the page, it may be due to a disabled Resource Governor. When the Resource Governor is disabled MEMORYBROKER_FOR_RESERVE induces artificial memory pressure.  
  
 To resolve this you need to enable the Resource Governor.  
  
 See [Enable Resource Governor](<../../../08_Operations/Resource_Governor/enable_resource_governor.md>) for information on Limits and Restrictions as well as guidance on enabling Resource Governor using Object Explorer, Resource Governor properties, or Transact-SQL.
