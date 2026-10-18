---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/concepts_e7919d/02_Key_concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline concepts - Key concepts

[← What are the benefits of pipelines?](<01_What_are_the_benefits_of_pipelines.md>) · [overview ↑](<_index.md>) · section 2/2 of [Pipeline concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Lakeflow pipelines are a declarative framework for batch and streaming pipelines in SQL and Python, with flows, streaming tables, materialized views, and sinks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The diagram below illustrates the most important concepts of pipelines.

![A diagram that shows how the core concepts of pipelines relate to each other at a very high level](<../../_media/dlt_core_concepts_8f517d_913f6a.png>)

### Datasets

A pipeline produces three types of datasets, each with different processing semantics:

| Dataset type | How records are processed |
| --- | --- |
| Streaming table | Each record is processed exactly one time, assuming an append-only source. Streaming tables are suited for ingestion and incremental processing of continuously growing data. |
| Materialized view | Results are recomputed as needed to reflect the current state of the data. Materialized views are suited for transformations, aggregations, or pre-computing results consumed by multiple downstream datasets. |
| View | Evaluated on demand, not persisted. Use views for intermediate transformations and checks that do not need to be published to a catalog. |

A *streaming table* is a form of Unity Catalog managed table that is also a streaming target. A streaming table can have one or more streaming flows (*Append*, *AUTO CDC*) written into it. You can define streaming flows explicitly and separately from their target streaming table, or implicitly as part of a streaming table definition.

A *materialized view* is also a form of Unity Catalog managed table and is a batch target. A materialized view can have one or more materialized view flows written into it. Materialized views differ from streaming tables in that you always define the flows implicitly as part of the materialized view definition.

For details, see [Streaming tables](<../streaming_tables.md>) and [Materialized views](<../materialized_views.md>).

#### When to use views, materialized views, and streaming tables

When implementing pipeline queries, choose the dataset type that best fits your use case.

Consider using a view to:

- Break a large or complex query into easier-to-manage queries.
- Validate intermediate results using expectations.
- Reduce storage and compute costs for results you don't need to persist. Because tables are materialized, they require additional computation and storage resources.

Consider using a materialized view when:

- Multiple downstream queries consume the table. Because a materialized view caches its results, downstream queries read the precomputed results instead of re-computing the query on each access.
- Other pipelines, jobs, or queries consume the table. Because a materialized view is materialized to a Unity Catalog table, consumers outside the pipeline that defines it can query it. Views are not materialized, so you can only use them within the same pipeline.
- You want to inspect the results of a query during development. Because a materialized view is materialized and can be queried outside of the pipeline, you can validate the correctness of computations during development. After validating, convert queries that do not require materialization into views.
- Your query performs aggregations or joins, or the source data can change due to updates and deletes rather than only growing. A materialized view keeps its results consistent with the current state of the source data, whereas a streaming table is designed for append-only sources and processes each record a single time.

Consider using a streaming table when:

- A query is defined against a data source that is continuously or incrementally growing.
- Query results should be computed incrementally.
- The pipeline needs high throughput and low latency.

Note

Streaming tables are always defined against streaming sources. You can also use streaming sources with `AUTO CDC ... INTO` to apply updates from CDC feeds. See [The AUTO CDC APIs: Simplify change data capture with pipelines](<../cdc/_index.md>).

### Flows

A flow is the foundational data processing concept in pipelines, and supports both streaming and batch semantics. A flow reads data from a source, applies user-defined processing logic, and writes the result into a target. Pipelines share the same streaming flow type (*Append*, *Update*, *Complete*) as Spark Structured Streaming. (Currently, only the *Append* and *Update* flows are exposed.) For more details, see [output modes in Structured Streaming](<../../22_Apache_Spark/output_mode/_index.md>).

Pipelines also provide additional flow types:

- *AUTO CDC* is a unique streaming flow in Lakeflow pipelines that handles out of order CDC events and supports both SCD Type 1 and SCD Type 2. Auto CDC is not available in SDP.
- *Materialized view* is a batch flow in pipelines that only processes new data and changes in the source tables whenever possible.

For details, see [Load and process data incrementally with Lakeflow pipeline flows](<../flows.md>).

### Sinks

A *sink* is a streaming target for a pipeline and supports Delta tables, Apache Kafka topics, Azure EventHubs topics, and custom Python data sources. A sink can have one or more streaming flows (*Append*, *Update*) written into it.

For details, see [Sinks in Lakeflow pipelines](<../sinks.md>).

### Pipelines

A *pipeline* is the unit of development and execution, and is the container for the flows, streaming tables, materialized views, and sinks that you define. You build a pipeline by defining these objects in your pipeline source code and then running the pipeline. While your pipeline runs, it analyzes the dependencies of your defined objects and orchestrates their order of execution and parallelization automatically.

For details, see [What are pipelines?](<../pipelines.md>).

You can also define standalone materialized views and streaming tables outside a Lakeflow pipeline, where Azure Databricks manages the pipeline for you. To compare the two approaches, see [Standalone pipelines vs. Lakeflow pipelines](<../standalone_pipelines.md>).

A pipeline runs in either triggered or continuous mode, which controls whether it refreshes available data and stops or keeps tables fresh as new data arrives. To compare the two modes, see [Triggered vs. continuous pipeline mode](<../pipeline_mode.md>).

## Data ingestion

Pipelines support all data sources available in Azure Databricks. Databricks recommends using streaming tables for most ingestion use cases. For files in cloud object storage, Auto Loader provides incremental, idempotent loading. For streaming data, pipelines can ingest directly from message buses such as Apache Kafka, Azure Event Hubs, Amazon Kinesis, and Google Pub/Sub. See [Load data in pipelines](<../load/_index.md>).

## Data quality

Expectations are optional clauses on datasets that validate data as it flows through the pipeline. You define an expectation as a SQL boolean constraint and specify what happens when a record fails: warn, drop the record, or fail the update. See [Manage data quality with pipeline expectations](<../expectations/_index.md>).

## Delta integration

All tables created and managed by pipelines are Delta tables. They have the same guarantees as Delta Lake, including ACID transactions, time travel, and schema enforcement. Pipelines add additional table properties and perform automatic maintenance using [predictive optimization](<../../21_Tables/predictive_optimization/_index.md>), including `OPTIMIZE` and `VACUUM` operations. See [What is Delta Lake in Azure Databricks?](<../../21_Tables/delta/_index.md>).

## Additional resources

- [How to use Spark Declarative Pipelines on Lakeflow](<../how_to_use_pipelines.md>)
- [Tutorial: Build an ETL pipeline using change data capture](<../tutorial_pipelines/_index.md>)
- [What are pipelines?](<../pipelines.md>)
- [Pipeline limitations](<../limitations.md>)
- [Pipeline developer reference](<../developer.md>)
