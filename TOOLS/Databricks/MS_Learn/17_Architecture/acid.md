---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/acid"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse/acid"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What are ACID guarantees on Azure Databricks?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/acid)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the ACID transaction guarantees between reads and writes on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse/acid](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/acid); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks uses Delta Lake by default for all reads and writes and builds upon the ACID guarantees provided by the [open source Delta Lake protocol](https://delta.io). ACID stands for atomicity, consistency, isolation, and durability.

- [Atomicity](#atomicity) means that all transactions either succeed or fail completely.
- [Consistency](#consistency) guarantees relate to how a given state of the data is observed by simultaneous operations.
- [Isolation](#isolation) refers to how simultaneous operations potentially conflict with one another.
- [Durability](#durability) means that committed changes are permanent.

While many data processing and warehousing technologies describe having ACID transactions, specific guarantees vary by system, and transactions on Azure Databricks might differ from other systems you've worked with.

Note

This page describes guarantees for tables backed by Delta Lake. Other data formats and integrated systems might not provide transactional guarantees for reads and writes.

All Azure Databricks writes to cloud object storage use transactional commits, which create metadata files starting with `_started_<id>` and `_committed_<id>` alongside data files. You do not need to interact with these files, as Azure Databricks routinely cleans up stale commit metadata files.

## How are transactions scoped on Azure Databricks?

By default, each SQL statement executes as its own atomic transaction against one table. You can also group multiple statements across multiple tables into a single atomic transaction using `BEGIN ATOMIC ... END;` syntax. All changes succeed together or roll back together. Transactions that span multiple tables require [catalog commits](<../21_Tables/catalog_commits.md>) enabled on participating tables. See [Transactions](<../21_Tables/transactions/_index.md>).

For managing concurrent transactions, Azure Databricks uses optimistic concurrency control. This means that there are no locks on reading or writing against a table, and deadlock is not a possibility.

By default, Azure Databricks provides snapshot isolation on reads and [write-serializable isolation](<../21_Tables/isolation.md>) on writes. While write-serializable isolation provides stronger guarantees than snapshot isolation, these protections apply only to write operations.

Read operations referencing multiple tables return the current version of each table at the time of access, but do not interrupt concurrent transactions that might modify referenced tables.

## How does Azure Databricks implement atomicity?

The transaction log controls commit atomicity. During a transaction, data files are written to the file directory backing the table. When the transaction completes, a new entry is committed to the transaction log that includes the paths to all files written during the transaction. Each commit increments the table version and makes new data files visible to read operations. The current state of the table comprises all data files marked valid in the transaction logs.

Data files are not tracked unless the transaction log records a new version. If a transaction fails after writing data files to a table, these data files will not corrupt the table state, but the files will not become part of the table. The `VACUUM` operation deletes all untracked data files in a table directory, including remaining uncommitted files from failed transactions.

## How does Azure Databricks implement durability?

Azure Databricks uses cloud object storage to store all data files and transaction logs. Cloud object storage has high availability and durability. Because transactions either succeed or fail completely and the transaction log lives alongside data files in cloud object storage, tables on Azure Databricks inherit the durability guarantees of the cloud object storage on which they're stored.

## How does Azure Databricks implement consistency?

Delta Lake uses optimistic concurrency control to provide transactional guarantees between writes. Under this mechanism, writes operate in three stages:

1. **Read**: Reads (if needed) the latest available version of the table to identify which files need to be modified (that is, rewritten).
   - Writes that are append-only do not read the current table state before writing. Schema validation leverages metadata from the transaction log.
2. **Write**: Writes data files to the directory used to define the table.
3. **Validate and commit**:
   - Checks whether the proposed changes conflict with any other changes that may have been concurrently committed since the snapshot that was read.
   - If there are no conflicts, all the staged changes are committed as a new versioned snapshot, and the write operation succeeds.
   - If there are conflicts, the write operation fails with a concurrent modification exception. This failure prevents corruption of data.

Optimistic concurrency assumes that most concurrent transactions on your data could not conflict with one another, but conflicts can occur. See [Isolation levels and write conflicts](<../21_Tables/isolation.md>).

## How does Azure Databricks implement isolation?

Azure Databricks uses write serializable isolation by default for all table writes and updates. Snapshot isolation is used for all table reads.

Write serializability and optimistic concurrency control work together to provide high throughput for writes. The current valid state of a table is always available, and a write can be started against a table at any time. Concurrent reads are only limited by throughput of the metastore and cloud resources.

See [Isolation levels and write conflicts](<../21_Tables/isolation.md>).

## Does Delta Lake support multi-table transactions?

Important

Transactions that write to Unity Catalog managed Iceberg tables are in [Private Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To join this preview, submit the [managed Iceberg tables preview enrollment form](https://docs.google.com/forms/d/e/1FAIpQLSeafqJ7ZLlE4BFXivZQwZWAghGC8wD78tH-9nA-VaO1TYcFTw/viewform?usp=header).

Yes. Tables with [catalog commits](<../21_Tables/catalog_commits.md>) enabled can participate in transactions that span multiple statements and multiple tables. See [Transactions](<../21_Tables/transactions/_index.md>).

Primary key and foreign key relationships on Azure Databricks are informational and not enforced. See [Declare primary key, foreign key, and unique constraints](<../21_Tables/constraints.md#pk-fk>).

## What does it mean that Delta Lake supports multi-cluster writes?

Delta Lake prevents data corruption when multiple clusters write to the same table concurrently. Some write operations can conflict during simultaneous execution, but don't corrupt the table. See [Isolation levels and write conflicts](<../21_Tables/isolation.md>).

## Can I modify a Delta table from different workspaces?

Yes, you can concurrently modify the same Delta table from different workspaces. Moreover, if one process is writing from a workspace, readers in other workspaces will see a consistent view.
