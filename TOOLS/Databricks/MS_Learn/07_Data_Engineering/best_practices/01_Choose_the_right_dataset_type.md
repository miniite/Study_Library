---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/01_Choose_the_right_dataset_type"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Choose the right dataset type

[← overview](<_index.md>) · [Use declarative CDC instead of imperative MERGE →](<02_Use_declarative_CDC_instead_of_imp.md>) · section 1/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipelines offer three dataset types: streaming tables, materialized views, and temporary views. Choosing the right type for each layer of your pipeline avoids unnecessary compute costs and keeps your code easy to reason about.

**Streaming tables** are the right choice for data ingestion and low-latency streaming transformations. Each input row is read and processed only once, which makes them ideal for append-only workloads, high-volume data, and event-driven processing from cloud storage or message buses.

**Materialized views** are the right choice for complex transformations and analytical queries. Their results are pre-computed and kept up to date using incremental refresh, so queries against them are fast. You can't directly modify the data in a materialized view; the query definition controls the output.

**Temporary views** are pipeline-scoped views that organize your transformation logic without materializing any data to storage. Use them for intermediate steps that don't need their own table.

The following table summarizes when to use each type:

| Use case | Recommended type | Reason |
| --- | --- | --- |
| Ingestion from cloud storage or a message bus | Streaming table | Processes each record once; handles high volume and append-only workloads. |
| CDC streams (inserts, updates, deletes) | Streaming table | Used as the target of `AUTO CDC ... INTO` for ordered, deduplicated CDC ingestion. |
| Complex aggregations and joins | Materialized view | Incrementally refreshed; avoids full recomputation on each update. |
| Dashboard query acceleration | Materialized view | Pre-computed results make queries faster than against raw tables. |
| Intermediate transformations (no downstream readers) | Temporary view | Organizes pipeline logic without incurring storage cost. |

For more information, see [Streaming tables](<../streaming_tables.md>), [Materialized views](<../materialized_views.md>), and [Pipeline concepts](<../concepts_e7919d/_index.md>).
