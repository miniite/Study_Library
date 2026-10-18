---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/faster_temp_table_and_table_variable_by_using"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Faster temp table and table variable by using memory optimization

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about converting temporary tables, table variables, or table-valued parameters to memory-optimized tables and table variables to improve performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

If you use temporary tables, table variables, or table-valued parameters, consider conversions of them to use memory-optimized tables and table variables to improve performance. The code changes are usually minimal.

This article describes:

- Scenarios which argue in favor of conversion to In-Memory.
- Technical steps for implementing the conversions to In-Memory.
- Prerequisites before conversion to In-Memory.
- A code sample that highlights the performance benefits of memory-optimization

## Sections (read in order)

1. [A. Basics of memory-optimized table variables](<01_A_Basics_of_memory_optimized_table.md>)
2. [B. Scenario: Replace global temp table](<02_B_Scenario_Replace_global_temp_tab.md>)
3. [C. Scenario: Replace session temp table](<03_C_Scenario_Replace_session_temp_ta.md>)
4. [D. Scenario: Table variable can be MEMORY_OPTIMIZED=ON](<04_D_Scenario_Table_variable_can_be_M.md>)
5. [E. Prerequisite FILEGROUP for SQL Server](<05_E_Prerequisite_FILEGROUP_for_SQL_S.md>)
6. [F. Quick test to prove speed improvement](<06_F_Quick_test_to_prove_speed_improv.md>)
7. [G. Predict active memory consumption](<07_G_Predict_active_memory_consumptio.md>)
