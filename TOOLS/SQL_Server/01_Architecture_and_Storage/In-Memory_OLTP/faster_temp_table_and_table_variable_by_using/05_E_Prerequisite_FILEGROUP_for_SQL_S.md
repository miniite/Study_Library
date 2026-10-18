---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/faster_temp_table_and_table_variable_by_using/05_E_Prerequisite_FILEGROUP_for_SQL_S"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Faster temp table and table variable by using memory optimization - E. Prerequisite FILEGROUP for SQL Server

[← D. Scenario: Table variable can be MEMORY_OPTIMIZED=ON](<04_D_Scenario_Table_variable_can_be_M.md>) · [F. Quick test to prove speed improvement →](<06_F_Quick_test_to_prove_speed_improv.md>) · section 5/7 of [Faster temp table and table variable by using memory optimization](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn about converting temporary tables, table variables, or table-valued parameters to memory-optimized tables and table variables to improve performance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/faster-temp-table-and-table-variable-by-using-memory-optimization); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On Microsoft SQL Server, to use memory-optimized features, your database must have a FILEGROUP that is declared with `MEMORY_OPTIMIZED_DATA`.

- Azure SQL Database doesn't require creating this FILEGROUP.

*Prerequisite:* The following Transact-SQL code for a FILEGROUP is a prerequisite for the long T-SQL code samples in later sections of this article.

1. You must use SSMS.exe or another tool that can submit T-SQL.
1. Paste the sample FILEGROUP T-SQL code into SSMS.
1. Edit the T-SQL to change its specific names and directory paths to your liking.

- All directories in the FILENAME value must preexist, except the final directory must not preexist.

1. Run your edited T-SQL.

- There's no need to run the FILEGROUP T-SQL more than one time, even if you repeatedly adjust and rerun the speed comparison T-SQL in the next subsection.

```sql
ALTER DATABASE InMemTest2
    ADD FILEGROUP FgMemOptim3 CONTAINS MEMORY_OPTIMIZED_DATA;
GO

ALTER DATABASE InMemTest2
    ADD FILE (NAME = N'FileMemOptim3a', FILENAME = N'C:\DATA\FileMemOptim3a'
    -- C:\DATA\ preexisted.
) TO FILEGROUP FgMemOptim3;
GO
```

The following script creates the filegroup for you and configures recommended database settings: [enable-in-memory-oltp.sql](https://github.com/microsoft/sql-server-samples/blob/master/samples/features/in-memory-database/in-memory-oltp/t-sql-scripts/enable-in-memory-oltp.sql)

For more information about `ALTER DATABASE ... ADD` for FILE and FILEGROUP, see:

- [ALTER DATABASE (Transact-SQL) File and Filegroup Options](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-database-transact-sql-file-and-filegroup-options)
- [The memory-optimized filegroup](<../the_memory_optimized_filegroup.md>)
