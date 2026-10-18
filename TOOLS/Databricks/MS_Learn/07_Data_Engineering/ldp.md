---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ldp"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark Declarative Pipelines on Lakeflow

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakeflow pipelines provide a framework for building batch and streaming data pipelines in SQL and Python, with built-in ingestion and data quality.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/](https://learn.microsoft.com/en-us/azure/databricks/ldp/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apache Spark™ Declarative Pipelines is a declarative framework for building batch and streaming data pipelines in SQL and Python. Lakeflow pipelines extend and are interoperable with Spark Declarative Pipelines, while running on the performance-optimized Databricks Runtime. Common use cases for pipelines include data ingestion from sources such as cloud storage (such as Amazon S3, Azure ADLS Gen2, and Google Cloud Storage) and message buses (such as Apache Kafka, Amazon Kinesis, Google Pub/Sub, Azure EventHub, and Apache Pulsar), and incremental batch and streaming transformations.

Note

Lakeflow pipelines require the [Premium plan](https://databricks.com/product/pricing/platform-addons). Contact your Databricks account team for more information.

The following topics help you get started with pipelines.

| Topic | Description |
| --- | --- |
| [How to use Lakeflow pipelines](<how_to_use_pipelines.md>) | **Start here.** Understand how to use pipelines across their lifecycle, and why, with links to the tasks at each stage. |
| [Pipeline concepts](<concepts_e7919d/_index.md>) | Learn about the high-level concepts of pipelines, including flows, streaming tables, and materialized views. |

For more in-depth information about pipelines, see:

| Topic | Description |
| --- | --- |
| [Tutorials](<tutorials.md>) | Follow tutorials to give you hands-on experience with using pipelines. |
| [Develop pipelines](<pipelines.md>) | Learn how to develop and test pipelines that create flows for ingesting and transforming data. |
| [Configure pipelines](<configure_pipeline/_index.md>) | Learn how to schedule and configure pipelines. |
| [Monitor pipelines](<observability.md>) | Learn how to monitor your pipelines and troubleshoot pipeline queries. |
| [Developers](<developer.md>) | Learn how to use Python and SQL when developing pipelines. |
| [Standalone pipelines](<../09_Data_warehousing/mv_st.md>) | Learn about creating standalone streaming tables and materialized views in Databricks SQL or Python. |
| [Best practices](<best_practices/_index.md>) | Learn recommended patterns for building reliable, efficient, and maintainable pipelines. |

## Additional resources

- [Choose an ETL approach on Azure Databricks](<choose_etl_approach.md>)
- [Pipeline limitations](<limitations.md>)
- [Pipeline developer reference](<developer.md>)
