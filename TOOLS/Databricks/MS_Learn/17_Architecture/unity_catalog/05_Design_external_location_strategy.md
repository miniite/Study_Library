---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/unity_catalog/05_Design_external_location_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 3: Design Unity Catalog architecture - Design external location strategy

[← Design storage credential strategy](<04_Design_storage_credential_strategy.md>) · [Design permission model →](<06_Design_permission_model.md>) · section 5/9 of [Phase 3: Design Unity Catalog architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Design Unity Catalog architecture to support data governance, access control, and data organization for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

External locations map storage credentials to specific cloud storage paths, enabling Unity Catalog to govern access to data stored outside of Unity Catalog-managed storage. Each external location combines a storage credential with a cloud storage URL prefix.

**External location use cases**

- Accessing existing data in cloud storage that predates Unity Catalog adoption.
- Creating external tables that reference data files managed by other systems.
- Sharing data with external systems that require direct file access.
- Storing large unstructured data (for example, videos, images, PDFs) in Unity Catalog volumes.

**External location design patterns**

- Create external locations at the highest common path prefix to minimize the number of locations.
- Use external locations that align with catalog or schema boundaries (for example, one external location per catalog).
- Separate external locations by environment (for example, dev, staging, production).
- Separate external locations by business unit or data domain when required.

**Best practices for external locations**

- Use external locations for data that must remain in specific cloud storage paths.
- Use Unity Catalog managed tables instead of external locations when possible (simpler governance and optimization).
- Use descriptive names that indicate the storage path and purpose (for example, `s3-sales-data-prod`, `adls-finance-reports-dev`).
- Grant access to external locations only to users who need to create external tables.
- Document external location purposes and data ownership.
