---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines/03_Step_1_Create_a_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture - Step 1: Create a pipeline

[← Change data capture in an ETL pipeline](<02_Change_data_capture_in_an_ETL_pipe.md>) · [Step 2: Create the sample data to import in this tutorial →](<04_Step_2_Create_the_sample_data_to_i.md>) · section 3/10 of [Tutorial: Build an ETL pipeline using change data capture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a new ETL pipeline to query your CDC data source and generate tables in your workspace.

1. In your workspace, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New** in the sidebar, then select **ETL Pipeline**. This opens the pipeline editor with a default pipeline name like `New Pipeline <date> <time>`.
2. Select the name and enter a descriptive name, such as `Pipelines with CDC tutorial`.
3. To the right of the name, click the catalog and schema to choose defaults for which you have write permissions.

   This catalog and schema are used by default, if you do not specify a catalog or schema in your code. Your code can write to any catalog or schema by specifying the full path. This tutorial uses the defaults that you specify here.
4. (Optional) In the `my_transformation` source file created for you, select **Python** or **SQL** from the language drop-down list to set the language for the file.
5. Click ![Code icon.](<../../_media/codeicon_10f426_d14f24.svg>) **Use sample code**.

The Lakeflow Pipelines Editor opens with sample files in your pipeline. You will add your own transformation files in later steps. Next, set up the sample data to import in the tutorial.
