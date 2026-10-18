---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/data_pipeline_get_started/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline with Lakeflow pipelines - Requirements

[← overview](<_index.md>) · [Step 1: Create a pipeline →](<02_Step_1_Create_a_pipeline.md>) · section 1/5 of [Tutorial: Build an ETL pipeline with Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to create and deploy an ETL (extract, transform, and load) pipeline with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started](https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To complete this tutorial, you must meet the following requirements:

- Be logged into a Azure Databricks workspace.
- Have [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) enabled for your workspace.
- Have [serverless compute](<../../18_Compute/serverless.md>) enabled for your account. Serverless Lakeflow pipelines are not available in all workspace regions. See [Features with limited regional availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support) for available regions.
- Have permission to [create a compute resource](<../../18_Compute/use_compute.md>) or [access to a compute resource](<../../18_Compute/use_compute.md#permissions>).
- Have permissions to [create a new schema in a catalog](<../../06_Data_guides/create_schema.md>). The required permissions are `USE CATALOG` and `CREATE SCHEMA`.
- Have permissions to [create a new volume in an existing schema](<../../06_Data_guides/utility_commands.md>). The required permissions are `USE SCHEMA` and `CREATE VOLUME`.

## About the dataset

The dataset used in this example is a subset of the [Million Song Dataset](http://labrosa.ee.columbia.edu/millionsong/), a collection of features and metadata for contemporary music tracks. This dataset is available in the [sample datasets](<../../06_Data_guides/databricks_datasets.md>) included in your Azure Databricks workspace.
