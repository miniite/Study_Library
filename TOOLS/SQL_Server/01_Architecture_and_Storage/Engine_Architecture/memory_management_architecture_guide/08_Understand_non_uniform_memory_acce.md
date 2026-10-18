---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture/memory_management_architecture_guide/08_Understand_non_uniform_memory_acce"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/Engine_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Memory management architecture guide - Understand non-uniform memory access

[← Buffer management](<07_Buffer_management.md>) · [Dynamic partition of memory objects →](<09_Dynamic_partition_of_memory_object.md>) · section 8/10 of [Memory management architecture guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn about memory management architecture in SQL Server, including changes to memory management in previous versions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide](https://learn.microsoft.com/en-us/sql/relational-databases/memory-management-architecture-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL Server is non-uniform memory access (NUMA) aware, and performs well on NUMA hardware without special configuration. As clock speed and the number of processors increase, it becomes increasingly difficult to reduce the memory latency required to use this extra processing power. To circumvent this, hardware vendors provide large L3 caches, but this is only a limited solution. NUMA architecture provides a scalable solution to this problem.

SQL Server is designed to take advantage of NUMA-based computers without requiring any application changes. For more information, see [Soft-NUMA (SQL Server)](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/soft-numa-sql-server).
