---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/12_Organize_pipelines_with_the_medall"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Organize pipelines with the medallion architecture

[← Use serverless compute](<11_Use_serverless_compute.md>) · [overview ↑](<_index.md>) · section 12/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The medallion architecture organizes data into three logical layers (bronze, silver, and gold), each with a distinct purpose. Mapping pipeline dataset types to the right layer keeps each layer's responsibilities clear and makes pipelines easier to maintain.

- **Bronze**: Use streaming tables to ingest raw data from cloud storage, message buses, or CDC sources. Bronze tables preserve the raw source data with minimal transformation, making it possible for silver or gold layers to reprocess from the source in the bronze layer if requirements change.
- **Silver**: Use streaming tables for incremental row-level transformations (filtering, cleaning, and parsing). Use materialized views when silver-layer logic involves enrichment joins against dimension tables or complex aggregations that benefit from incremental refresh.
- **Gold**: Use materialized views to pre-compute aggregations, metrics, and summaries served to dashboards, reporting tools, and downstream consumers.

Separate ingestion (bronze) and transformation (silver and gold) into distinct pipelines whenever possible. Decoupling the layers lets you schedule, monitor, and troubleshoot each layer independently, and a failure in a transformation pipeline doesn't block new data from landing in bronze.

For more information, see [Streaming tables](<../streaming_tables.md>) and [Materialized views](<../materialized_views.md>).
