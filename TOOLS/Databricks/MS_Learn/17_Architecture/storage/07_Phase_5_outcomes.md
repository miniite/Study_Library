---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/storage/07_Phase_5_outcomes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 5: Design storage architecture - Phase 5 outcomes

[← Storage architecture recommendations](<06_Storage_architecture_recommendatio.md>) · [overview ↑](<_index.md>) · section 7/7 of [Phase 5: Design storage architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Design storage architecture for Azure Databricks workspaces and Unity Catalog, including workspace storage, Unity Catalog storage, and encryption strategies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After completing Phase 5, you should have:

- Storage architecture designed for workspaces (customer-managed vs Azure Databricks-managed).
- Unity Catalog storage architecture designed (managed vs external vs foreign objects).
- Storage isolation strategy defined (by environment, business unit, or data domain).
- Authentication strategy designed (for example, IAM roles, Access Connectors, or service accounts).
- Encryption strategy selected (Azure Databricks-managed keys vs customer-managed keys).
- Storage network security patterns defined (for example, bucket policies, storage firewalls, VPC endpoints).
- Multi-region storage considerations documented (if applicable).
- Hub-and-spoke storage design evaluated (for enterprise deployments).
- DBFS migration strategy planned (for existing deployments with DBFS data).

**Next phase**: [Phase 6: Design Delta Lake architecture](<../delta_lake/_index.md>)

**Implementation guidance**: For step-by-step instructions to implement your storage design, see [Connect to cloud object storage using Unity Catalog](<../../06_Data_guides/cloud_storage/_index.md>).
