---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transactions_with_memory_optimized_tables/03_Isolation_levels"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions with memory-optimized tables - Isolation levels

[← Transaction initiation modes](<02_Transaction_initiation_modes.md>) · [Transaction phases and lifetime →](<04_Transaction_phases_and_lifetime.md>) · section 3/6 of [Transactions with memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn about transactions for memory-optimized tables and natively compiled stored procedures and how they differ from transactions for disk-based tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists the possible levels of transaction isolation, in sequence from least isolation to most. For details about conflicts that can occur and retry logic to deal with these conflicts, see [Conflict Detection and Retry Logic](#conflict-detection-and-retry-logic).

| Isolation Level | Description |
| --- | --- |
| `READ UNCOMMITTED` | Not available: you can't access memory-optimized tables under Read Uncommitted isolation. You can still access memory-optimized tables under `SNAPSHOT` isolation if you set the session-level `TRANSACTION ISOLATION LEVEL` to `READ UNCOMMITTED`, by using the `WITH (SNAPSHOT)` table hint or setting the database setting `MEMORY_OPTIMIZED_ELEVATE_TO_SNAPSHOT` to `ON`. |
| `READ COMMITTED` | Supported for memory-optimized tables only when the autocommit mode is in effect. You can still access memory-optimized tables under `SNAPSHOT` isolation if you set the session-level `TRANSACTION ISOLATION LEVEL` to `READ COMMITTED`, by using the `WITH (SNAPSHOT)` table hint or setting the database setting `MEMORY_OPTIMIZED_ELEVATE_TO_SNAPSHOT` to `ON`.<br /><br />If you set the database option `READ_COMMITTED_SNAPSHOT` to `ON`, you can't access both a memory-optimized and a disk-based table under `READ COMMITTED` isolation in the same statement. |
| `SNAPSHOT` | Supported for memory-optimized tables.<br /><br />Internally `SNAPSHOT` is the least demanding transaction isolation level for memory-optimized tables.<br /><br />`SNAPSHOT` uses fewer system resources than does `REPEATABLE READ` or `SERIALIZABLE`. |
| `REPEATABLE READ` | Supported for memory-optimized tables. The guarantee provided by `REPEATABLE READ` isolation is that, at commit time, no concurrent transaction has updated any of the rows read by this transaction.<br /><br />Because of the optimistic model, concurrent transactions aren't prevented from updating rows read by this transaction. Instead, at commit time, this transaction validated that `REPEATABLE READ` isolation hasn't been violated. If it has, this transaction is rolled back and must be retried. |
| `SERIALIZABLE` | Supported for memory-optimized tables.<br /><br />Named *Serializable* because the isolation is so strict that it's almost a bit like having the transactions run in series rather than concurrently. |
