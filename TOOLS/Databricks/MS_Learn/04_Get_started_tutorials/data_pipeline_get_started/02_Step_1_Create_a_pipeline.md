---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/data_pipeline_get_started/02_Step_1_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline with Lakeflow pipelines - Step 1: Create a pipeline

[← Requirements](<01_Requirements.md>) · [Step 2: Develop your pipeline logic →](<03_Step_2_Develop_your_pipeline_logic.md>) · section 2/5 of [Tutorial: Build an ETL pipeline with Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to create and deploy an ETL (extract, transform, and load) pipeline with Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started](https://learn.microsoft.com/en-us/azure/databricks/getting-started/data-pipeline-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

First, create a pipeline by defining the datasets in files (called *source code*) using pipeline syntax. Each source code file can contain only one language, but you can add multiple language-specific files in the pipeline. To learn more, see [Spark Declarative Pipelines on Lakeflow](<../../07_Data_Engineering/ldp.md>)

This tutorial uses serverless compute and Unity Catalog. For all configuration options that are not specified, use the default settings. If serverless compute is not enabled or supported in your workspace, you can complete the tutorial as written using default compute settings.

To create a new pipeline, follow these steps:

1. In your workspace, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New** in the sidebar, then select **ETL Pipeline**. This opens the pipeline editor with a default pipeline name like `New Pipeline <date> <time>`.
2. (Optional) Select the name and enter a descriptive name for the pipeline.
3. (Optional) To the right of the name, click the catalog and schema to set different defaults.
4. (Optional) In the `my_transformation` source file created for you, select **Python** or **SQL** from the language drop-down list to set the language for the file.
5. Click ![Code icon.](<../../_media/codeicon_10f426_d14f24.svg>) **Use sample code**.

Sample code in your selected language appears in the `my_transformation` file in the `transformations` folder.
