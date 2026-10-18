---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/architecture/01_How_a_traditional_database_is_buil"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase architecture - How a traditional database is built

[← overview](<_index.md>) · [The Lakebase architecture →](<02_The_Lakebase_architecture.md>) · section 1/5 of [Lakebase architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how Lakebase separates stateless Postgres compute from a durable storage layer of safekeepers, pageservers, and cloud object storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before looking at Lakebase, consider the model it replaces. A conventional Postgres database is a monolith. A single machine runs the query engine and writes both the [write-ahead log (WAL)](https://www.postgresql.org/docs/current/wal-intro.html) and the data files to a disk attached at a local mount point. Traditionally these disks were truly local, part of the same machine, but as infrastructure evolved they are often network-attached storage devices instead.

The WAL and the data files play two complementary roles:

- **The WAL speeds up writes.** Postgres appends each change to the log sequentially before acknowledging a commit, which is fast and durable on a single disk.
- **The data files speed up reads.** Postgres materializes the current version of every page into data files, so a query can read a row without replaying the log.

![A traditional database monolith on a single machine, where the query engine writes to a write-ahead log and reads from data files on local disk.](<../../_media/lakebase_db_monolith_28aea4_60329d.png>)

Accessing all your data through one machine has drawbacks:

- Durability is tied directly to that machine's physical infrastructure. You also have to pre-provision storage and predict how much your workload will grow, which complicates both cost management and resiliency planning.
- High availability and many kinds of horizontal scaling require physical clones of the whole database.
- If that machine fails, you can lose data. Techniques like RAID storage reduce this risk, but the added redundancy can significantly increase the cost of running the system.
