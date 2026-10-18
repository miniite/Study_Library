---
id: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning/sql_server_transaction_locking_and_row_versio/20_Row_versioning_based_isolation_lev"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/05_Concurrency/Isolation_and_Row_Versioning"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction locking and row versioning guide - Row versioning-based isolation levels in the Database Engine - Behavior when reading data

[← Row versioning-based isolation levels in the Database Engine](<19_Row_versioning_based_isolation_lev.md>) · [Row versioning-based isolation levels in the Database Engine - Behavior when modifying data →](<21_Row_versioning_based_isolation_lev.md>) · section 20/32 of [Transaction locking and row versioning guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/32)** - Transaction locking and row versioning guide
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When transactions running under row versioning-based isolation read data, the read operations don't acquire shared (`S`) locks on the data being read, and therefore don't block transactions that are modifying data. Also, the overhead of locking resources is minimized as the number of locks acquired is reduced. `READ COMMITTED` isolation using row versioning and `SNAPSHOT` isolation are designed to provide statement-level or transaction-level read consistency of versioned data.

All queries, including transactions running under row versioning-based isolation levels, acquire schema stability (`Sch-S`) locks during compilation and execution. Because of this, queries are blocked when a concurrent transaction holds a schema modification (`Sch-M`) lock on the table. For example, a data definition language (DDL) operation acquires a `Sch-M` lock before it modifies the schema information of the table. Transactions, including those running under a row versioning-based isolation level, are blocked when attempting to acquire a `Sch-S` lock. Conversely, a query holding a `Sch-S` lock blocks a concurrent transaction that attempts to acquire a `Sch-M` lock.

When a transaction using the `SNAPSHOT` isolation level starts, the instance of the Database Engine records all of the currently active transactions. When the `SNAPSHOT` transaction reads a row that has a version chain, the Database Engine follows the chain and retrieves the row where the transaction sequence number is:

- Closest to but lower than the sequence number of the snapshot transaction reading the row.

- Not in the list of the transactions active when the snapshot transaction started.

Read operations performed by a `SNAPSHOT` transaction retrieve the last version of each row that had been committed at the time the `SNAPSHOT` transaction started. This provides a transactionally consistent snapshot of the data as it existed at the start of the transaction.

`READ COMMITTED` transactions using row versioning operate in much the same way. The difference is that the `READ COMMITTED` transaction doesn't use its own transaction sequence number when choosing row versions. Each time a statement is started, the `READ COMMITTED` transaction reads the latest transaction sequence number issued for that instance of the Database Engine. This is the transaction sequence number used to select the row versions for that statement. This allows `READ COMMITTED` transactions to see a snapshot of the data as it exists at the start of each statement.

> **Note**
> Even though `READ COMMITTED` transactions using row versioning provides a transactionally consistent view of the data at a statement level, row versions generated or accessed by this type of transaction are maintained until the transaction completes.
