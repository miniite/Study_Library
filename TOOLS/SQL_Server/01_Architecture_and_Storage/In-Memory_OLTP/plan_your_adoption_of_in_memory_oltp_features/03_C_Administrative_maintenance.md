---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/plan_your_adoption_of_in_memory_oltp_features/03_C_Administrative_maintenance"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Plan your adoption of In-Memory OLTP Features in SQL Server - C. Administrative maintenance

[← B. Unsupported features](<02_B_Unsupported_features.md>) · [D. Performance →](<04_D_Performance.md>) · section 3/6 of [Plan your adoption of In-Memory OLTP Features in SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how the adoption of In-Memory OLTP features in SQL Server affects other aspects of your business system.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/plan-your-adoption-of-in-memory-oltp-features-in-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes differences in database administration where memory-optimized tables are used.

### C.1 Identity seed reset, increment > 1

[DBCC CHECKIDENT](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkident-transact-sql), to reseed an IDENTITY column, cannot be used on a memory-optimized table.

The increment value is restricted to exactly 1 for an IDENTITY column on a memory-optimized table.

### C.2 DBCC CHECKDB cannot validate memory-optimized tables

The [DBCC CHECKDB](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkdb-transact-sql) command does nothing when its target is a memory-optimized table. The following steps are a work-around:

1. [Back up the transaction log](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-a-transaction-log-sql-server).

2. Back up the files in the memory-optimized FILEGROUP to a null device. The backup process invokes a checksum validation.

    If corruption is found, proceed with the next steps.

3. Copy data from your memory-optimized tables into disk-based tables, for temporary storage.

4. Restore the files of the memory-optimized FILEGROUP.

5. INSERT INTO the memory-optimized tables the data you temporarily stored in the disk-based tables.

6. DROP the disk-based tables that temporarily held the data.
