---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/architecture/04_How_a_write_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase architecture - How a write works

[← Storage layer](<03_Storage_layer.md>) · [What this architecture enables →](<05_What_this_architecture_enables.md>) · section 4/5 of [Lakebase architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how Lakebase separates stateless Postgres compute from a durable storage layer of safekeepers, pageservers, and cloud object storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A write flows from compute through the storage layer:

1. Postgres modifies the affected pages in memory and produces WAL records.
2. Compute streams the WAL records to the safekeepers.
3. When a quorum of safekeepers acknowledges the records, the transaction commits and the client receives success.
4. Pageservers apply the WAL asynchronously and persist the updated pages to object storage.

![The Lakebase write path, where Postgres streams WAL to safekeepers whose quorum acknowledgment commits the transaction before pageservers apply it.](<../../_media/lakebase_write_path_79d961_3345db.png>)

A transaction is durable as soon as a quorum of safekeepers has the WAL record, because the log alone is enough to reconstruct the data. Pageservers rebuild and store the data pages afterward, off the commit path, so writes stay fast without putting any committed change at risk.

## How a read works

Reads check a hierarchy of caches, from fastest to slowest, and stop at the first layer that has the page:

1. **Buffer pool (memory):** The Postgres shared buffers in compute RAM.
2. **Local compute cache:** A disk-backed cache on the compute node, sized relative to the compute's memory.
3. **Pageserver:** On a cache miss, compute requests the page from a pageserver, which reconstructs it at the requested LSN.
4. **Object storage:** The pageserver reads from object storage internally when needed. Queries don't reach object storage directly.

![The Lakebase read cache hierarchy from fastest to slowest: buffer pool, local compute cache, pageserver, and object storage.](<../../_media/lakebase_read_path_74beac_4fc385.png>)
