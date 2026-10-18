---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/faster_temp_table_and_table_variable_by_using/04_D_Scenario_Table_variable_can_be_M"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Faster temp table and table variable by using memory optimization - D. Scenario: Table variable can be MEMORY_OPTIMIZED=ON

[← C. Scenario: Replace session temp table](<03_C_Scenario_Replace_session_temp_ta.md>) · [E. Prerequisite FILEGROUP for SQL Server →](<05_E_Prerequisite_FILEGROUP_for_SQL_S.md>) · section 4/7 of [Faster temp table and table variable by using memory optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn about converting temporary tables, table variables, or table-valued parameters to memory-optimized tables and table variables to improve performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A traditional table variable represents a table in the `tempdb` database. For much faster performance, you can memory-optimize your table variable.

Here's the T-SQL for a traditional table variable. Its scope ends when either the batch or the session ends.

```sql
DECLARE @tvTableD TABLE (
    Column1 INT NOT NULL,
    Column2 CHAR (10));
```

### Convert inline to explicit

The preceding syntax is said to create the table variable *inline*. The inline syntax doesn't support memory-optimization. So let us convert the inline syntax to the explicit syntax for the TYPE.

*Scope:* The TYPE definition created by the first go-delimited batch persists even after the server is shut down and restarted. But after the first go delimiter, the declared table @tvTableC persists only until the next go is reached and the batch ends.

```sql
CREATE TYPE dbo.typeTableD AS TABLE (
    Column1 INT NOT NULL,
    Column2 CHAR (10));
GO

SET NOCOUNT ON;

DECLARE @tvTableD AS dbo.typeTableD;
INSERT INTO @tvTableD (Column1) VALUES (1), (2);
SELECT * FROM @tvTableD;
GO
```

#### D.2 Convert explicit on-disk to memory-optimized

A memory-optimized table variable doesn't reside in `tempdb`. Memory-optimization results in speed increases that are often 10 times faster or more.

The conversion to memory-optimized is achieved in only one step. Enhance the explicit TYPE creation as follows, which adds:

- An index. Again, each memory-optimized table must have at least one index.
- MEMORY_OPTIMIZED = ON.

```sql
CREATE TYPE dbo.typeTableD AS TABLE (
    Column1 INT NOT NULL INDEX ix1,
    Column2 CHAR (10))
    WITH (MEMORY_OPTIMIZED = ON);
```

Done.
