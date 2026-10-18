---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/architecture/03_Storage_layer"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase architecture - Storage layer

[← The Lakebase architecture](<02_The_Lakebase_architecture.md>) · [How a write works →](<04_How_a_write_works.md>) · section 3/5 of [Lakebase architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how Lakebase separates stateless Postgres compute from a durable storage layer of safekeepers, pageservers, and cloud object storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The storage layer is durable and operates independently of compute. It has three components.

### Safekeepers

Safekeepers are the WAL, pulled out of the single machine and made highly available. As Postgres produces WAL records, it streams them to a group of safekeepers that replicate the log across a quorum using a Paxos-based consensus protocol.

A transaction commits when a quorum of safekeepers acknowledges the WAL record, not when a single machine finishes a local `fsync`. Durability comes from replication across nodes rather than from one disk.

### Pageservers

Pageservers are the data files, pulled out and rebuilt from the WAL. A pageserver consumes the WAL stream from the safekeepers and materializes page versions on demand. When compute requests a page at a specific log sequence number (LSN), the pageserver reconstructs and returns it.

Pageservers act as a write-through cache above object storage. They asynchronously persist materialized pages to cloud object storage, and page reconstruction doesn't block a transaction commit.

### Cloud object storage

Cloud object storage is the durability foundation for the entire storage layer. It holds the page data that pageservers persist.

On Azure, Lakebase persists data to Azure Blob Storage.

Object storage stays off the hot query path. Only pageservers read from it. For details on how storage redundancy works and why it is independent of the compute high availability setting, see [Storage architecture](<../storage_architecture.md>).
