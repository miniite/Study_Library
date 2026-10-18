---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/architecture/02_The_Lakebase_architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase architecture - The Lakebase architecture

[← How a traditional database is built](<01_How_a_traditional_database_is_buil.md>) · [Storage layer →](<03_Storage_layer.md>) · section 2/5 of [Lakebase architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how Lakebase separates stateless Postgres compute from a durable storage layer of safekeepers, pageservers, and cloud object storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase keeps the same responsibilities but separates them into two independent layers:

- A **compute layer** that runs standard, stateless Postgres.
- A **storage layer** made up of safekeepers, pageservers, and cloud object storage.

The two roles from the monolith map directly onto the new components. The WAL, which sped up writes, becomes the **safekeepers**, which scale writes. The data files, which sped up reads, become the **pageservers**, which scale reads.

![The Lakebase architecture with a stateless Postgres compute layer above a storage layer of safekeepers, pageservers, and object storage.](<../../_media/lakebase_architecture_f138a8_e33dd5.png>)

Because data lives in cloud object storage rather than on a single machine, Lakebase delivers elastic, scalable compute and durable writes replicated across availability zones. There's no storage to provision: you pay only for the storage you consume, and you don't have to plan around failure modes like running out of disk.

This model also improves performance. Lakebase writes each change directly to multiple locations, so it avoids the overhead of traditional torn-write protection and block alignment. Because every write already goes to multiple locations, performance stays consistent whether or not high availability is enabled.

The following table maps each part of the monolith to its Lakebase counterpart.

| Traditional monolith | Lakebase | Role |
| --- | --- | --- |
| Single machine | Stateless compute | Runs the Postgres query engine |
| Local WAL disk | Safekeepers | Durably records every committed change |
| Local data files | Pageservers and object storage | Materializes and stores page versions |

## Compute layer

The compute layer runs Postgres. It holds only transient state: the Postgres shared buffers in memory and a local compute cache backed by fast local disk. It owns no durable data.

Because compute owns no durable state:

- It can be replaced, restarted, autoscaled, or scaled to zero without moving or losing data.
- Instead of writing to a local filesystem, it streams the WAL to the storage layer.
- Multiple compute instances can attach to the same storage layer, which is how Lakebase [read replicas](<../read_replicas.md>) and [fast failover](<../high_availability/_index.md>) work.
