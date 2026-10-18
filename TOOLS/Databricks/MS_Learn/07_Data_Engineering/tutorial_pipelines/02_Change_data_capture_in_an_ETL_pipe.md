---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines/02_Change_data_capture_in_an_ETL_pipe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture - Change data capture in an ETL pipeline

[← Requirements](<01_Requirements.md>) · [Step 1: Create a pipeline →](<03_Step_1_Create_a_pipeline.md>) · section 2/10 of [Tutorial: Build an ETL pipeline using change data capture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/10)** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Change data capture (CDC) is the process that captures changes in records made to a transactional database (for example, MySQL or PostgreSQL) or a data warehouse. CDC captures operations like data deletes, appends, and updates, typically as a stream to re-materialize tables in external systems. CDC enables incremental loading while eliminating the need for bulk-load updates.

Note

To simplify this tutorial, skip setting up an external CDC system. Assume it's running and saving CDC data as JSON files in cloud object storage (S3, ADLS, or GCS). This tutorial uses the `Faker` library to generate the data used in the tutorial.

### Capturing CDC

A variety of CDC tools are available. One of the leading open source solutions is Debezium, but other implementations that simplify data sources exist, such as Fivetran, Qlik Replicate, StreamSets, Talend, Oracle GoldenGate, and AWS DMS.

In this tutorial, you use CDC data from an external system like Debezium or DMS. Debezium captures every changed row. It typically sends the history of data changes to Kafka topics or saves them as files.

You must ingest the CDC information from the `customers` table (JSON format), check that it is correct, and then materialize the customers table in the Lakehouse.

### CDC input from Debezium

For each change, you receive a JSON message containing all the fields of the row being updated (`id`, `firstname`, `lastname`, `email`, `address`). The message also includes additional metadata:

- `operation`: An operation code, typically (`DELETE`, `APPEND`, `UPDATE`).
- `operation_date`: The date and timestamp for the record for each operation action.

Tools like Debezium can produce more advanced output, such as the row value before the change, but this tutorial omits them for simplicity.
