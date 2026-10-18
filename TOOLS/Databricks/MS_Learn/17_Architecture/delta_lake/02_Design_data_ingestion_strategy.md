---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/delta_lake/02_Design_data_ingestion_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 6: Design Delta Lake architecture - Design data ingestion strategy

[← Design medallion architecture](<01_Design_medallion_architecture.md>) · [Design table management strategy →](<03_Design_table_management_strategy.md>) · section 2/7 of [Phase 6: Design Delta Lake architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Design Delta Lake storage architecture, medallion architecture patterns, and data governance strategies for your Azure Databricks lakehouse.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Ingesting data into the bronze layer is the first step in the medallion architecture. Design your ingestion strategy based on data sources, volumes, and latency requirements.

### Ingestion methods

**Lakeflow Connect**

Lakeflow Connect is a managed data ingestion service provided by Azure Databricks that can regularly sync data from external sources into Azure Databricks without writing a single line of code.

**Partner ingestion tools**

Tools such as Fivetran can also ingest data from sources not supported by Lakeflow Connect. Any such raw and unstructured data should be stored in Unity Catalog volumes (rather than external locations).

**Custom ingestion pipelines**

For complex transformation requirements or unsupported sources, build custom ingestion pipelines using Lakeflow pipelines or notebooks.

### Ingestion patterns

**Batch ingestion**

- Schedule regular data loads (for example, hourly, daily, weekly).
- Best for large volumes of historical data.
- Lower cost compared to streaming.
- Acceptable latency for analytical workloads.

**Streaming ingestion**

- Continuous data ingestion with low latency.
- Use Lakeflow pipelines with Auto Loader for streaming file ingestion.
- Best for real-time analytics and operational use cases.
- Higher compute costs but fresh data.

**Change data capture (CDC)**

- Capture and apply incremental changes from source systems.
- Efficient for large tables with frequent updates.
- Preserves data lineage and audit trail.
- Supported by Lakeflow Connect and Lakeflow pipelines.

**Best practices for data ingestion**

- Use Unity Catalog volumes for landing raw data before bronze ingestion.
- Implement idempotent ingestion to handle retries safely.
- Use Auto Loader for efficient file ingestion from cloud storage.
- Configure retention policies for landing zone data.
- Monitor ingestion pipelines for failures and data quality issues.
