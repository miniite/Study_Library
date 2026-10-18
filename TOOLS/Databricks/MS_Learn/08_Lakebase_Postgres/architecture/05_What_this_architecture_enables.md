---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/architecture/05_What_this_architecture_enables"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase architecture - What this architecture enables

[← How a write works](<04_How_a_write_works.md>) · [overview ↑](<_index.md>) · section 5/5 of [Lakebase architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how Lakebase separates stateless Postgres compute from a durable storage layer of safekeepers, pageservers, and cloud object storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Separating stateless compute from durable storage is what makes several Lakebase features possible:

| Feature | What it enables |
| --- | --- |
| [Autoscaling](<../autoscaling.md>) | Because compute is stateless, Lakebase scales compute size up or down in response to workload without moving data. |
| [Scale-to-zero](<../scale_to_zero.md>) | Compute can pause completely while storage persists, and data is immediately available when compute resumes. |
| [Instant branches](<../branches/_index.md>) | Create an isolated, writable copy of your database in seconds. Because branching is a copy-on-write metadata operation against shared storage, it duplicates no data. |
| [Read replicas](<../read_replicas.md>) | Multiple compute instances read from the same storage layer, so replicas need no data copies and start in seconds. |
| [Point-in-time queries](<../point_in_time_branching.md>) | Because the storage layer retains history, compute can attach to a past point in time and read the database as it existed then, without copying data back into place. |
| [Fast failover](<../high_availability/_index.md>) | Failover promotes a secondary compute instance that attaches to the existing storage, with no data to move. |
| RPO = 0 (no committed data loss) | Lakebase durably records every committed transaction before acknowledging it, so you lose no committed data when compute fails, restarts, or scales to zero. |

## How this architecture supports LTAP

Because Lakebase durably stores every committed change in cloud object storage, the same data can serve analytical workloads alongside transactions without a separate replication pipeline. This is the foundation for Lake Transactional and Analytical Processing (LTAP), where a single copy of your data supports both transactional and analytical engines. To learn how LTAP builds on this architecture, see [LTAP architecture](<../ltap_overview/_index.md>).

## Next steps

- **Storage architecture:** Learn how storage redundancy works and why it is independent of the compute high availability setting. See [Storage architecture](<../storage_architecture.md>).
- **Database branches:** See how branches use copy-on-write storage to create instant, isolated environments. See [Branches](<../branches/_index.md>).
- **Read replicas:** Add read-only compute instances that share the same storage layer. See [Read replicas](<../read_replicas.md>).
- **Core concepts:** Review the full set of concepts that make Lakebase unique. See [Core concepts](<../core_concepts.md>).
