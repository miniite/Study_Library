---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/storage/03_Design_access_and_authentication_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 5: Design storage architecture - Design access and authentication strategy

[← Design Unity Catalog storage architecture](<02_Design_Unity_Catalog_storage_archi.md>) · [Design encryption strategy →](<04_Design_encryption_strategy.md>) · section 3/7 of [Phase 5: Design storage architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Design storage architecture for Azure Databricks workspaces and Unity Catalog, including workspace storage, Unity Catalog storage, and encryption strategies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks recommends using Unity Catalog to manage access to all data, and in particular recommends using managed tables wherever possible. Unity Catalog fully manages storage layout, metadata, and governance for managed tables.

To manage access to external cloud storage that holds tables and volumes, Unity Catalog uses external locations, which define a path to cloud storage and the credentials required to access that location. Beyond cloud storage, Unity Catalog also manages permissions for tables, models, and other assets, and can federate to external catalogs.

### Authentication methods by cloud

**Azure authentication architecture**

In Azure, use Azure Azure Databricks Access Connectors (managed identities) for Unity Catalog to access customer storage:

1. Create an Azure Azure Databricks Access Connector (a managed identity resource)
2. Grant the Access Connector appropriate permissions on storage accounts using Azure RBAC (for example, Storage Blob Data Contributor)
3. Register the Access Connector resource ID as a storage credential in Unity Catalog
4. Create external locations that use the storage credential

**Best practices for Azure authentication**

- Use separate Access Connectors for different storage accounts or data domains.
- Apply least-privilege permissions using Azure RBAC roles.
- Limit network access using storage firewalls and private endpoints.
- Enable Azure Monitor to audit access to storage accounts.
