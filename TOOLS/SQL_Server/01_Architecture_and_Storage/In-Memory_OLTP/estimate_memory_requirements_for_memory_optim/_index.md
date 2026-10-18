---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/estimate_memory_requirements_for_memory_optim"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Estimate Memory Requirements for Memory-Optimized Tables

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about memory use and management scenarios for memory-optimized tables in SQL Server, which require sufficient memory for all the rows and indexes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/estimate-memory-requirements-for-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Memory-optimized tables require that sufficient memory exist to keep all of the rows and indexes in memory. Because memory is a finite resource, it's important that you understand and manage memory usage on your system. The topics in this section cover common memory use and management scenarios.

It's important to have a reasonable estimate of each memory-optimized table's memory needs so you can provision the server with sufficient memory. That applies to both new tables, and tables migrated from disk-based tables. This section describes how to estimate the amount of memory that you need to hold data for a memory-optimized table. 

If you're considering a migration from disk-based tables to memory-optimized tables, see [Determining if a Table or Stored Procedure Should Be Ported to In-Memory OLTP](<../determining_if_a_table_or_stored_procedure_sh/_index.md>) for guidance on which tables are best to migrate. All the topics under [Migrating to In-Memory OLTP](<../plan_your_adoption_of_in_memory_oltp_features/_index.md>) provide guidance on migrating from disk-based to memory-optimized tables.

## Sections (read in order)

1. [Basic Guidance for Estimating Memory Requirements](<01_Basic_Guidance_for_Estimating_Memo.md>)
2. [Detailed Computation of Memory Requirements](<02_Detailed_Computation_of_Memory_Req.md>)
3. [Memory fragmentation](<03_Memory_fragmentation.md>)
