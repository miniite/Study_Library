---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/storage/06_Storage_architecture_recommendatio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 5: Design storage architecture - Storage architecture recommendations

[← Hub-and-spoke storage design](<05_Hub_and_spoke_storage_design.md>) · [Phase 5 outcomes →](<07_Phase_5_outcomes.md>) · section 6/7 of [Phase 5: Design storage architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Design storage architecture for Azure Databricks workspaces and Unity Catalog, including workspace storage, Unity Catalog storage, and encryption strategies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Recommended**

- Use Unity Catalog managed tables and do not provide storage-level access to buckets.
- Explicitly define storage locations at the catalog or schema level rather than relying on metastore-level defaults.
- Separate storage by environment (for example, dev, staging, production) using different storage containers.
- Use volumes for Unity Catalog-secured Portable Operating System Interface (POSIX)-style file paths.
- Avoid legacy data access patterns such as mounting cloud storage and instance profiles wherever possible.
- Evaluate whether customer-managed encryption keys (for both managed services and storage) are needed for increased control over data at rest.
- Use Azure Databricks-managed OpenSharing to share tables across clouds and regions.

**Avoid**

- Do not use the root bucket (DBFS) for storage of customer data.
- Do not store production data on DBFS (Databricks File System).
- Do not register external tables across regions (metastores).
- Do not provide storage-level access (for example, S3 bucket access, ADLS container access) directly to users.
- Do not rely on default metastore-level storage locations for production data.
