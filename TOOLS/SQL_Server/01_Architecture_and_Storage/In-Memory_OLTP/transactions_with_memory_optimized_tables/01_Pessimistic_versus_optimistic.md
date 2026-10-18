---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transactions_with_memory_optimized_tables/01_Pessimistic_versus_optimistic"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions with memory-optimized tables - Pessimistic versus optimistic

[← overview](<_index.md>) · [Transaction initiation modes →](<02_Transaction_initiation_modes.md>) · section 1/6 of [Transactions with memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about transactions for memory-optimized tables and natively compiled stored procedures and how they differ from transactions for disk-based tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The functional differences between memory-optimized tables and disk-based tables come from pessimistic versus optimistic approaches to transaction integrity. Memory-optimized tables use the optimistic approach:

- Pessimistic approach uses locks to block potential conflicts before they occur. Lock are taken when the statement is executed, and released when the transaction is committed.

- Optimistic approach detects conflicts as they occur, and performs validation checks at commit time.
  - Error 1205, a deadlock, can't occur for a memory-optimized table.

The optimistic approach has less overhead and is usually more efficient, partly because transaction conflicts are uncommon in most applications. The main functional difference between the pessimistic and optimistic approaches is that if a conflict occurs, in the pessimistic approach you wait, while in the optimistic approach one of the transactions fails and needs to be retried by the client. The functional differences are bigger when the `REPEATABLE READ` isolation level is in force, and are biggest for the `SERIALIZABLE` level.
