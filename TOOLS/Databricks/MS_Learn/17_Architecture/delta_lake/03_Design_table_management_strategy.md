---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/delta_lake/03_Design_table_management_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 6: Design Delta Lake architecture - Design table management strategy

[← Design data ingestion strategy](<02_Design_data_ingestion_strategy.md>) · [Hub-and-spoke medallion design →](<04_Hub_and_spoke_medallion_design.md>) · section 3/7 of [Phase 6: Design Delta Lake architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Design Delta Lake storage architecture, medallion architecture patterns, and data governance strategies for your Azure Databricks lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tables and volumes can be created as managed or external. Understanding the trade-offs helps you design the right table strategy.

### Managed vs external tables

**Managed tables and volumes**

Unity Catalog manages access to external tables and volumes from Azure Databricks, but doesn't control underlying files or fully manage the storage location of those files. Managed tables and volumes, on the other hand, are fully managed by Unity Catalog and stored in a managed storage location associated with the containing schema.

Azure Databricks recommends managed volumes and managed tables for most workloads because they simplify configuration, optimization, and governance. New features, such as predictive optimization and managed DR, are available only for managed tables.

**External tables and volumes**

The biggest difference with external is that managed tables do not offer the simple folder structure of `schema_name/table_name`, instead using an internal GUID-style folders. These folders should only be accessed via Unity Catalog.

**When to use external tables**

- Data must remain in specific cloud storage paths for regulatory or compliance reasons.
- External systems require direct file access to the data.
- Sharing data with systems that cannot use OpenSharing.
- Existing data that cannot be migrated to managed storage.

**Best practices for table management**

- Use managed tables for all new lakehouse data (bronze, silver, gold).
- Use managed volumes for landing zone and raw unstructured data.
- Reserve external tables only for data that must remain in specific paths.
- Document ownership and lifecycle policies for all tables.
- Enable predictive optimization for frequently queried managed tables.
