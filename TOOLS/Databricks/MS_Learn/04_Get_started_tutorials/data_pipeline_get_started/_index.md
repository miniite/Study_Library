---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/data_pipeline_get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline with Lakeflow pipelines

**Learn page, split into 5 sections** · `get-started` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and deploy an ETL (extract, transform, and load) pipeline with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started](https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This tutorial explains how to create and deploy an ETL (extract, transform, and load) pipeline for data orchestration using Lakeflow pipelines and Auto Loader. An ETL pipeline implements the steps to read data from source systems, transform that data based on requirements, such as data quality checks and record de-duplication, and write the data to a target system, such as a data warehouse or a data lake.

In this tutorial, you will use pipelines and Auto Loader to:

- Ingest raw source data into a target table.
- Transform the raw source data and write the transformed data to two target materialized views.
- Query the transformed data.
- Automate the ETL pipeline with a Databricks job.

For more information about pipelines and Auto Loader, see [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>) and [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/)

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 1: Create a pipeline](<02_Step_1_Create_a_pipeline.md>)
3. [Step 2: Develop your pipeline logic](<03_Step_2_Develop_your_pipeline_logic.md>)
4. [Step 3: Explore the datasets created by your pipeline](<04_Step_3_Explore_the_datasets_create.md>)
5. [Step 4: Create a job to run the pipeline](<05_Step_4_Create_a_job_to_run_the_pip.md>)
