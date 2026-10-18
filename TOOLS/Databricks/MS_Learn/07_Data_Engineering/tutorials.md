---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorials"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorials"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakeflow pipelines tutorials

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorials)

<!-- explainer:start -->
> **From Microsoft Learn** - Step-by-step Lakeflow pipelines tutorials, from your first pipeline to CDC, geospatial, and file-processing pipelines and source-controlled bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorials](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorials); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These tutorials give you hands-on experience with Lakeflow pipelines, from your first pipeline to ETL with CDC, geospatial ingestion, and source-controlled bundles.

## Get started with Lakeflow pipelines

| Topic | Description |
| --- | --- |
| [Tutorial: Build an ETL pipeline with Lakeflow pipelines](<../04_Get_started_tutorials/data_pipeline_get_started/_index.md>) | This tutorial shows you how to create and deploy a simple ETL (extract, transform, and load) pipeline for data orchestration and Auto Loader. |

## Tutorials

| Topic | Description |
| --- | --- |
| [Tutorial: Create your first pipeline using the Lakeflow Pipelines Editor](<tutorial_get_started.md>) | This tutorial walks you through creating your first pipeline by extending the sample code that is created with a new pipeline. |
| [Tutorial: Build an ETL pipeline using change data capture](<tutorial_pipelines/_index.md>) | This tutorial walks you through the steps to create and deploy an ETL pipeline with change data capture (CDC) using Auto Loader. |
| [ETL in Databricks SQL](<../09_Data_warehousing/sql_etl_tutorial/_index.md>) | This tutorial walks you through building an incremental ETL pipeline in Databricks SQL using streaming tables, `AUTO CDC`, and materialized views. |
| [Tutorial: Build a geospatial pipeline with native spatial types](<tutorial_spatial_pipelines/_index.md>) | This tutorial walks you through building a geospatial pipeline that ingests GPS data, converts coordinates to native spatial types, and joins against warehouse geofences using Lakeflow pipelines and Auto Loader. |
| [Tutorial: Build a file-processing pipeline with the FILE type](<tutorial_file_pipelines/_index.md>) | This tutorial walks you through building a pipeline that ingests unstructured files as `FILE` references and parses document content with AI functions using Lakeflow pipelines and Auto Loader. |
| [Create a source-controlled pipeline](<source_controlled/_index.md>) | This tutorial shows you how to create a source-controlled pipeline using Declarative Automation Bundles and Git folders. |
| [Convert a pipeline into a bundle project](<convert_to_dab/_index.md>) | This tutorial shows you how to convert an existing pipeline into a Declarative Automation Bundles project, to provide easier maintenance and automated deployment to target environments. |
