---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/survey_of_initial_areas_in_in_memory_oltp"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Survey of Initial Areas in In-Memory OLTP

**Learn page, split into 11 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn the basics of the In-Memory OLTP performance features of SQL Server and Azure SQL Database with quick explanations and core code samples for developers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/survey-of-initial-areas-in-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

  
This article is for the developer who is in a hurry to learn the basics of the In-Memory OLTP performance features of Microsoft SQL Server and Azure SQL Database.  
  
For In-Memory OLTP, this article provides the following:  
  
- Quick explanations of the features.  
- Core code samples that implement the features.  
  
  
SQL Server and SQL Database have only minor variations in their support of In-Memory technologies.  
  
  
In the wild some bloggers refer to the In-Memory OLTP as *Hekaton*.  
  
  
<a name="benefits-of-in-memory-features-21a"></a>

## Sections (read in order)

1. [Benefits of In-Memory Features](<01_Benefits_of_In_Memory_Features.md>)
2. [Features of In-Memory OLTP](<02_Features_of_In_Memory_OLTP.md>)
3. [3. Create an optimized FILEGROUP](<03_3_Create_an_optimized_FILEGROUP.md>)
4. [4. Create a memory-optimized table](<04_4_Create_a_memory_optimized_table.md>)
5. [5. Create a natively compiled stored procedure (native proc)](<05_5_Create_a_natively_compiled_store.md>)
6. [6. Execute the native proc](<06_6_Execute_the_native_proc.md>)
7. [How In-Memory OLTP features work so much faster](<07_How_In_Memory_OLTP_features_work_s.md>)
8. [Trade-offs of In-Memory features](<08_Trade_offs_of_In_Memory_features.md>)
9. [Advanced considerations for memory-optimized tables](<09_Advanced_considerations_for_memory.md>)
10. [Advanced considerations for natively compiled modules](<10_Advanced_considerations_for_native.md>)
11. [Documentation guide for memory-optimized tables](<11_Documentation_guide_for_memory_opt.md>)
