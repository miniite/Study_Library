---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture

**Learn page, split into 10 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You create and deploy an ETL (extract, transform, and load) pipeline with change data capture (CDC) using Lakeflow pipelines for data orchestration and Auto Loader. An ETL pipeline implements the steps to read data from source systems, transform that data based on requirements, such as data quality checks and record de-duplication, and write the data to a target system, such as a data warehouse or a data lake.

In this tutorial, you'll use data from a `customers` table in a MySQL database to:

- Extract the changes from a transactional database using Debezium or another tool and save them to cloud object storage (S3, ADLS, or GCS). In this tutorial, you skip setting up an external CDC system and instead generate fake data to simplify the tutorial.
- Use Auto Loader to incrementally load the messages from cloud object storage, and store the raw messages in the `customers_cdc` table. Auto Loader infers the schema and handles schema evolution.
- Create the `customers_cdc_clean` table to check data quality using expectations. For example, the `id` should never be `null` because it's used to run upsert operations.
- Perform `AUTO CDC ... INTO` on the cleaned CDC data to upsert changes into the final `customers` table.
- Show how a pipeline can create a type 2 slowly changing dimension (SCD2) table to track all changes.

The goal is to ingest the raw data in near real time and build a table for your analyst team while ensuring data quality.

The tutorial uses the medallion Lakehouse architecture, where it ingests raw data through the bronze layer, cleans and validates data with the silver layer, and applies dimensional modeling and aggregation using the gold layer. See [What is the medallion lakehouse architecture?](<../../17_Architecture/medallion/_index.md>) for more information.

The implemented flow looks like this:

![Pipeline with CDC](<../../_media/dlt_tutorial_cdc_pipeline_7d2c1d_57cb9b.png>)

For more information about pipeline, Auto Loader, and CDC see [Spark Declarative Pipelines on Lakeflow](<../ldp.md>), [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/), and [Change data capture and snapshots](<../what_is_cdc/_index.md>)

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Change data capture in an ETL pipeline](<02_Change_data_capture_in_an_ETL_pipe.md>)
3. [Step 1: Create a pipeline](<03_Step_1_Create_a_pipeline.md>)
4. [Step 2: Create the sample data to import in this tutorial](<04_Step_2_Create_the_sample_data_to_i.md>)
5. [Step 3: Incrementally ingest data with Auto Loader](<05_Step_3_Incrementally_ingest_data_w.md>)
6. [Step 4: Cleanup and expectations to track data quality](<06_Step_4_Cleanup_and_expectations_to.md>)
7. [Step 5: Materialize the customers table with an AUTO CDC flow](<07_Step_5_Materialize_the_customers_t.md>)
8. [Step 6: Track update history with slowly changing dimension type 2 (SCD2)](<08_Step_6_Track_update_history_with_s.md>)
9. [Step 7: Create a materialized view that tracks who has changed their information the most](<09_Step_7_Create_a_materialized_view.md>)
10. [Step 8: Create a job to run the ETL pipeline](<10_Step_8_Create_a_job_to_run_the_ETL.md>)
