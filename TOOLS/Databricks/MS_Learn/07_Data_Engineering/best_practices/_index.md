---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines

**Learn page, split into 12 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/)

<!-- explainer:start -->
> **From Microsoft Learn** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apply these recommended patterns when designing, building, and operating pipelines, whether you're starting a new pipeline or improving an existing one.

The following pages go deeper on specific design decisions:

| Topic | Description |
| --- | --- |
| [Dimensional modeling in Lakeflow pipelines](<../dimensional_modeling.md>) | Model gold-layer data as facts and dimensions in a star schema, and map dimensional modeling onto pipeline dataset types. |
| [Processing guarantees in Lakeflow pipelines](<../processing_guarantees/_index.md>) | Understand idempotency and where you get exactly-once processing by default, versus the edges where you need to add idempotent writes. |
| [Organize datasets across Lakeflow pipelines](<../organize_datasets.md>) | Decide how many datasets belong in a single pipeline, and when to split work into separate pipelines. |
| [Production readiness for Lakeflow pipelines](<../production_readiness.md>) | Walk a checklist across data quality, reliability, observability, deployment, cost, and governance before you run a pipeline unattended. |

## Sections (read in order)

1. [Choose the right dataset type](<01_Choose_the_right_dataset_type.md>)
2. [Use declarative CDC instead of imperative MERGE](<02_Use_declarative_CDC_instead_of_imp.md>)
3. [Enforce data quality with expectations](<03_Enforce_data_quality_with_expectat.md>)
4. [Parameterize your pipelines](<04_Parameterize_your_pipelines.md>)
5. [Choose between triggered and continuous pipeline mode](<05_Choose_between_triggered_and_conti.md>)
6. [Use liquid clustering for data layout](<06_Use_liquid_clustering_for_data_lay.md>)
7. [Manage pipelines with CI/CD and Declarative Automation Bundles](<07_Manage_pipelines_with_CI_CD_and_De.md>)
8. [Streaming best practices](<08_Streaming_best_practices.md>)
9. [Optimize pipeline performance](<09_Optimize_pipeline_performance.md>)
10. [Monitor your pipelines](<10_Monitor_your_pipelines.md>)
11. [Use serverless compute](<11_Use_serverless_compute.md>)
12. [Organize pipelines with the medallion architecture](<12_Organize_pipelines_with_the_medall.md>)
