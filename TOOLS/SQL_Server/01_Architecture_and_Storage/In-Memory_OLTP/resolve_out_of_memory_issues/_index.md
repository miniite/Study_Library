---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/resolve_out_of_memory_issues"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Resolve Out Of Memory issues

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about out-of-memory situations in SQL Server In-Memory OLTP, how to restore and resolve impacts, resolve page allocation failures, and best practices.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/resolve-out-of-memory-issues); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

In-Memory OLTP uses more memory and in different ways than SQL Server does. It is possible that the amount of memory you installed and allocated for In-Memory OLTP becomes inadequate for your growing needs. If so, you could run out of memory. This topic covers how to recover from an OOM situation. See [Monitor and Troubleshoot Memory Usage](<../monitor_and_troubleshoot_memory_usage/_index.md>) for guidance that can help you avoid many OOM situations.

## Sections (read in order)

1. [Covered in this topic](<01_Covered_in_this_topic.md>)
2. [Resolve database restore failures due to OOM](<02_Resolve_database_restore_failures.md>)
3. [Resolve impact of low memory or OOM conditions on the workload](<03_Resolve_impact_of_low_memory_or_OO.md>)
4. [Resolve page allocation failures due to insufficient memory when sufficient memory is available](<04_Resolve_page_allocation_failures_d.md>)
5. [Best Practices using In-Memory OLTP in a VM environment](<05_Best_Practices_using_In_Memory_OLT.md>)
