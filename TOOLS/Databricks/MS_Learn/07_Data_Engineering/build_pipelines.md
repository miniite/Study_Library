---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/build_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/build-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build pipelines

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/build-pipelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Tasks for building and running Lakeflow pipelines: load and transform data, apply data quality checks, write datasets, and test.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/build-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/build-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Build Lakeflow pipelines by loading and transforming data, applying data quality checks, and writing results to your target tables. The following topics cover the tasks involved in building and running pipelines.

To learn the declarative concepts behind pipelines (datasets, flows, and the pipeline graph), see [Pipeline concepts](<concepts_e7919d/_index.md>). For a step-by-step walkthrough, see [Tutorial: Build an ETL pipeline using change data capture](<tutorial_pipelines/_index.md>).

| Topic | Description |
| --- | --- |
| [Develop in the Lakeflow Pipelines Editor](<multi_file_editor/_index.md>) | Author, run, and debug pipelines in the editor, with a pipeline graph, data previews, and selective execution. |
| [Use Genie Code for pipeline development](<de_agent/_index.md>) | Generate, edit, and debug pipeline code from a single prompt with Genie Code in the editor. |
| [Manage identities and privileges](<privileges.md>) | Control the identity that runs a pipeline and who can create, run, refresh, and view pipelines and their output. |
| [Load data](<load/_index.md>) | Ingest data into your pipeline from cloud object storage and streaming message buses. |
| [Transform data](<transform/_index.md>) | Apply transformations, joins, and aggregations to build derived datasets. |
| [Full refresh for streaming tables](<full_refresh_st.md>) | Reprocess all source data to rebuild a streaming table. |
| [Data quality](<expectations/_index.md>) | Validate records with expectations and control what happens when a record fails. |
| [Write datasets](<ldp_sinks.md>) | Write pipeline results to sinks such as Apache Kafka and Azure Event Hubs, and use flows to write to streaming targets. |

## Additional resources

- [Optimize stateful processing with watermarks](<stateful_processing/_index.md>)
- [Incremental refresh for materialized views](<incremental_refresh/_index.md>)
- [Access materialized views and streaming tables using external systems](<external_access.md>)
- [Develop and debug pipelines with a notebook (legacy)](<notebook_devex.md>)
- [Develop pipeline code in your local development environment](<develop_locally.md>)
- [Use parameters with pipelines](<parameters/_index.md>)
- [Convert a pipeline into a bundle project](<convert_to_dab/_index.md>)
- [Prepare your data for GDPR compliance](<gdpr/_index.md>)
