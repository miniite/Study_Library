---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/transactions_with_memory_optimized_tables/04_Transaction_phases_and_lifetime"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions with memory-optimized tables - Transaction phases and lifetime

[← Isolation levels](<03_Isolation_levels.md>) · [Conflict detection and retry logic →](<05_Conflict_detection_and_retry_logic.md>) · section 4/6 of [Transactions with memory-optimized tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn about transactions for memory-optimized tables and natively compiled stored procedures and how they differ from transactions for disk-based tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/transactions-with-memory-optimized-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a memory-optimized table is involved, the lifetime of a transaction goes through the phases shown in the following image:

![Diagram showing in-memory transaction lifetime.](<../../../_media/memory_optimized_transactions_33fc77.png>)

Descriptions of the phases follow.

### Phase 1 of 3: Regular processing

- This phase executes all queries and DML statements in the query.

- During this phase, the statements see the version of the memory-optimized tables as of the logical start time of the transaction.

### Phase 2 of 3: Validation

- The validation phase begins by assigning the end time, which marks the transaction as logically complete. This completion makes all changes of the transaction visible to other transactions that take a dependency on this transaction. The dependent transactions can't commit until this transaction successfully commits. In addition, transactions that hold such dependencies can't return result sets to the client, to ensure the client only sees data that is successfully committed to the database.

- This phase comprises the repeatable read and serializable validation. For repeatable read validation, it checks whether the transaction updated any of the rows it read. For serializable validation, it checks whether the transaction inserted a row into any data range it scanned. Per the table in [Isolation Levels and Conflicts](#isolation-levels), both repeatable read and serializable validation can happen when using snapshot isolation, to validate consistency of unique and foreign key constraints.

### Phase 3 of 3: Commit processing

- During the commit phase, the process writes the changes to durable tables to the log, and the process writes the log to disk. Then, the process returns control to the client.

- After commit processing completes, the process notifies all dependent transactions that they can commit.

As always, keep your transactional units of work as minimal and brief as is valid for your data needs.
