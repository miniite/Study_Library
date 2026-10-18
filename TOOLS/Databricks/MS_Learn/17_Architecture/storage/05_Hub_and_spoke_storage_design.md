---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/storage/05_Hub_and_spoke_storage_design"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 5: Design storage architecture - Hub-and-spoke storage design

[← Design encryption strategy](<04_Design_encryption_strategy.md>) · [Storage architecture recommendations →](<06_Storage_architecture_recommendatio.md>) · section 5/7 of [Phase 5: Design storage architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Design storage architecture for Azure Databricks workspaces and Unity Catalog, including workspace storage, Unity Catalog storage, and encryption strategies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The hub-and-spoke storage design pattern is a common architecture for enterprise Unity Catalog deployments. This pattern centralizes shared data assets in hub storage while allowing domain-specific data in spoke storage.

**Hub-and-spoke storage characteristics**

- **Hub storage**: Contains organization-wide shared data assets (for example, customer master data, reference data, centrally curated datasets).
- **Spoke storage**: Contains domain-specific data owned and managed by business units (for example, sales analytics, marketing campaigns).
- **Storage separation**: Hub and domain catalogs use dedicated storage with separate storage credentials.
- **Managed tables preference**: For structured data in the lakehouse, use managed tables.
- **Volumes for raw data**: Use volumes to access landing, raw, or unstructured data (which can sit outside the lakehouse because third parties usually require access to these storage locations directly).
- **External tables for sharing**: Use external tables to share data outside of the lakehouse (to other systems not able to use OpenSharing or that need direct access to the storage location).

**Best practices for hub-and-spoke storage design**

- Use hub storage for organization-wide shared data that multiple domains consume.
- Use spoke storage for domain-specific data owned by business units.
- Separate storage credentials and external locations for hub and each spoke.
- Use Azure Databricks-managed OpenSharing to share data from hub to spokes.
- Document data ownership and lineage for hub and spoke storage.
- Note: The metastore storage is now optional and recommended not to be used.
