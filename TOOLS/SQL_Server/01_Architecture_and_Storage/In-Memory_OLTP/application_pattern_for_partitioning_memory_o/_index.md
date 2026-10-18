---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/application_pattern_for_partitioning_memory_o"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/application-pattern-for-partitioning-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Application pattern for partitioning memory-optimized tables

**Learn page, split into 2 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/application-pattern-for-partitioning-memory-optimized-tables)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the In-Memory OLTP application design pattern that stores current, active data in a memory-optimized table and older data in a partitioned table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/application-pattern-for-partitioning-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/application-pattern-for-partitioning-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

In-Memory OLTP supports an application design pattern that prioritizes performance for current data. This pattern applies when current data is read or updated significantly more often than older data. The current data is considered *active* or *hot*, and the older data is *cold*.

The main idea is to store *hot* data in a memory-optimized table. On a weekly or monthly basis, older data that becomes *cold* is moved to a partitioned table. The partitioned table has its data stored on a disk or other hard drive, not in memory.

Typically, this design uses a **[datetime2](https://learn.microsoft.com/en-us/sql/t-sql/data-types/datetime2-transact-sql)** key to enable the move process to efficiently distinguish between hot versus cold data.

## Sections (read in order)

1. [Advanced partitioning](<01_Advanced_partitioning.md>)
2. [Code sample](<02_Code_sample.md>)
