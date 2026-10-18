---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/storage_architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/storage-architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Storage architecture

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/storage-architecture)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Lakebase separates storage from compute and maintains highly available data in Databricks-managed cloud storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/storage-architecture](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/storage-architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase separates storage from compute. Your database data lives in a Databricks-managed distributed storage layer, independent of the compute instances that run your queries. Storage persists and remains highly available whether your compute is running, paused, or scaling.

For an overview of how the compute and storage layers work together, including safekeepers and pageservers, see [Lakebase architecture](<architecture/_index.md>).

![Storage architecture showing compute connecting to zone-redundant distributed storage, which persists to Databricks-managed cloud object storage.](<../_media/storage_architecture_1b9e64_964032.png>)

Note

On Azure, Lakebase persists data to Azure Blob Storage as the cloud object storage layer. Depending on the region, storage uses either locally redundant storage (LRS) or zone-redundant storage (ZRS). LRS replicates data across multiple copies within a single datacenter, providing high durability within the region. ZRS replicates data across multiple availability zones. Databricks manages the storage redundancy tier. It isn't customer-configurable.

## Storage layer

Lakebase uses a distributed storage architecture. No single machine holds the authoritative state of your database. Lakebase also persists data to Databricks-managed cloud object storage, the durability foundation for the entire storage layer. Cloud object storage is designed for extremely high durability and doesn't rely on asynchronous replication, so replication lag doesn't affect durability. Azure Databricks manages storage redundancy configuration.

On Azure, Lakebase persists data to Azure Blob Storage as the cloud object storage layer.

## Storage redundancy is independent of compute HA

Azure Databricks manages Lakebase storage redundancy and availability independently of the high availability (HA) compute setting. Enabling or disabling HA doesn't affect storage redundancy.

High availability is a compute-layer feature. It pre-provisions a secondary compute instance in a separate availability zone for automatic failover. Storage redundancy and compute HA are independent layers.

| Characteristic | Storage redundancy | Compute high availability (HA) |
| --- | --- | --- |
| Mandatory | Yes | No |
| Customer-configurable | No | Yes |
| What it protects | Data durability and availability | Ability to execute queries |

![Side-by-side comparison showing storage redundancy is unchanged whether compute HA is disabled or enabled.](<../_media/storage_ha_comparison_b8bf81_a01e98.png>)

## How storage separation enables other features

The separation of storage from compute enables several Lakebase features:

- **Zero data loss (RPO = 0):** Because Lakebase durably records every committed transaction in the storage layer before acknowledging it, you lose no committed data when compute fails, restarts, scales to zero, or fails over.
- **Instant branches:** Lakebase creates branches using copy-on-write against shared storage. The process duplicates no data.
- **Read replicas:** Multiple compute instances read from the same shared storage layer. This approach requires no data replication.
- **Scale-to-zero:** Compute pauses, but storage persists. Data is immediately available when compute resumes.
- **Fast failover:** Because storage is separate from compute, failover doesn't involve moving data. Lakebase promotes a secondary compute instance, which connects to the existing storage.

## Related information

- **High availability:** Configure compute-level redundancy for automatic failover across availability zones. See [High availability](<high_availability/_index.md>).
- **Manage high availability:** Enable and configure the HA compute setting on your endpoint. See [Manage high availability](<manage_high_availability/_index.md>).
- **Database branches:** Learn how branches use copy-on-write storage to create instant isolated environments. See [Branches](<branches/_index.md>).
- **Read replicas:** Add read-only compute instances that read from the same storage layer without data replication. See [Read replicas](<read_replicas.md>).
