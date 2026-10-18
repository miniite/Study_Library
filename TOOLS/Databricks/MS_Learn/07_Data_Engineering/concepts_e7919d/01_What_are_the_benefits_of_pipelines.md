---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/concepts_e7919d/01_What_are_the_benefits_of_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline concepts - What are the benefits of pipelines?

[← overview](<_index.md>) · [Key concepts →](<02_Key_concepts.md>) · section 1/2 of [Pipeline concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Lakeflow pipelines are a declarative framework for batch and streaming pipelines in SQL and Python, with flows, streaming tables, materialized views, and sinks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In contrast to developing data engineering processes with the [Apache Spark](<../../22_Apache_Spark/pyspark.md>) and [Spark Structured Streaming](<../../22_Apache_Spark/concepts.md>) APIs on the Databricks Runtime using manual orchestration via [Lakeflow Jobs](<../jobs.md>), the declarative nature of pipelines provides the following benefits:

- **Automatic orchestration**: Pipelines run processing steps (called "flows") in the correct order with maximum parallelism, and retry transient failures progressively: from the Spark task, to the flow, to the entire pipeline.
- **Declarative processing**: Declarative functions reduce hundreds of lines of manual Spark and Structured Streaming code to a few. The [AUTO CDC API](<../cdc/_index.md>) handles change data capture (CDC) events, including SCD Type 1 and Type 2, without manual code for out-of-order events or streaming concepts like watermarks.
- **Incremental processing**: An [incremental processing](<../incremental_refresh/_index.md>) engine keeps materialized views current: you write transformation logic with batch semantics, and the engine reprocesses only new or changed source data when possible.
