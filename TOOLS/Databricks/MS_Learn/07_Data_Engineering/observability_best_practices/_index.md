---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/observability_best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Observability in Azure Databricks for jobs, Lakeflow pipelines, and Lakeflow Connect

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor streaming workloads in Lakeflow Jobs, Lakeflow pipelines, and Lakeflow Connect: key metrics, event log queries, cost tracking, and log export.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/observability-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitoring your streaming applications' performance, cost, and health is essential to building reliable, efficient ETL pipelines. Azure Databricks provides observability features across Lakeflow Jobs, Lakeflow pipelines, and Lakeflow Connect to help diagnose bottlenecks, optimize performance, and manage resource usage and costs.

These best practices span the following areas:

- Key streaming performance metrics
- Event log schemas and example queries
- Streaming query monitoring
- Cost observability using system tables
- Exporting logs and metrics to external tools

## Sections (read in order)

1. [Key metrics for streaming observability](<01_Key_metrics_for_streaming_observab.md>)
2. [Cluster logs and metrics](<02_Cluster_logs_and_metrics.md>)
3. [System tables](<03_System_tables.md>)
4. [Lakeflow pipelines](<04_Lakeflow_pipelines.md>)
5. [Lakeflow Jobs](<05_Lakeflow_Jobs.md>)
