---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/delta_lake/01_Design_medallion_architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 6: Design Delta Lake architecture - Design medallion architecture

[← overview](<_index.md>) · [Design data ingestion strategy →](<02_Design_data_ingestion_strategy.md>) · section 1/7 of [Phase 6: Design Delta Lake architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Design Delta Lake storage architecture, medallion architecture patterns, and data governance strategies for your Azure Databricks lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The medallion architecture organizes data into layers to improve data quality as it progresses through the pipeline. This pattern is fundamental to building a well-structured lakehouse.

In its simplest form, the medallion architecture consists of three layers: bronze layer (raw data), silver layer (refined data), and gold layer (business-ready data).

### Bronze layer (raw data)

Ingest source data into the first layer of the lakehouse and persist it there. When all downstream data is created from the bronze layer, you can rebuild the subsequent layers from this layer if needed.

**Bronze layer characteristics**

- **Source of truth**: Raw data exactly as it arrives from source systems.
- **Minimal transformation**: Data stored in its original format (or converted to Delta for auditability).
- **Immutable**: Data is append-only, never updated or deleted.
- **Schema-on-read**: Flexible schema handling for diverse source systems.
- **Audit trail**: For some applications (such as GDPR or regulated data), it may be appropriate to convert this layer to Delta format.

**Best practices for bronze layer**

- Preserve all source data fields for complete auditability.
- Use Unity Catalog volumes for landing raw files.
- Implement incremental ingestion to avoid full reprocessing.
- Partition by ingestion date for efficient data management.
- Document data sources and ingestion schedules.

### Silver layer (refined data)

The purpose of the second layer is to hold cleansed, refined, filtered, and aggregated data.

**Silver layer characteristics**

- **Data quality**: Removes duplicates, handles missing values, enforces schema.
- **Enrichment**: Joins data from multiple sources to create integrated datasets.
- **Standardization**: Applies consistent data types, formats, and naming conventions.
- **Business rules**: Implements validation rules and business logic.
- **Serves analytics**: Foundation for reporting, dashboards, and machine learning.

**Best practices for silver layer**

- Implement data quality checks and monitoring.
- Use Unity Catalog managed tables for silver layer data.
- Partition by business dimensions (for example, date, region, product).
- Document transformation logic and business rules.
- Establish SLAs for data freshness.

### Gold layer (business-ready data)

The third layer is created around business or project needs. It provides a different view as data products to other business units or projects, preparing data around security needs (for example, anonymized data) or optimizing for performance (for example, pre-aggregated views).

**Gold layer characteristics**

- **Business-specific**: Tailored to specific use cases and consumers.
- **Performance-optimized**: Pre-aggregated, denormalized for fast queries.
- **Access-controlled**: Implements row-level security and column masking.
- **Consumer-ready**: Structured for BI tools, applications, and machine learning models.
- **Data products**: Published as reusable datasets across the organization.

**Best practices for gold layer**

- Create separate gold tables for different business units or use cases.
- Use dynamic views for row-level and column-level security.
- Implement predictive optimization for frequently queried tables.
- Document data lineage from bronze through gold.
- Publish data products through Unity Catalog with clear ownership.

### Landing zone consideration

Pipelines in larger organizations often have an additional landing zone in the cloud. The landing zone receives raw files from external systems before ingestion into the bronze layer.

**Landing zone patterns**

- **Cloud object storage**: S3, ADLS Gen2, or GCS buckets for file drops.
- **Unity Catalog volumes**: Secure POSIX-style file access with Unity Catalog governance.
- **Third-party access**: External systems can write directly to landing zones.
- **Notification triggers**: Use event notifications to trigger ingestion pipelines.

For comprehensive medallion architecture guidance, see [What is the medallion lakehouse architecture?](<../medallion/_index.md>).
