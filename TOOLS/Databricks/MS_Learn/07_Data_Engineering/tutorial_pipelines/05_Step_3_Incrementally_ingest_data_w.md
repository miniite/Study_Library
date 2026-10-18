---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines/05_Step_3_Incrementally_ingest_data_w"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture - Step 3: Incrementally ingest data with Auto Loader

[← Step 2: Create the sample data to import in this tutorial](<04_Step_2_Create_the_sample_data_to_i.md>) · [Step 4: Cleanup and expectations to track data quality →](<06_Step_4_Cleanup_and_expectations_to.md>) · section 5/10 of [Tutorial: Build an ETL pipeline using change data capture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/10)** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The next step is to ingest the raw data from the (faked) cloud storage into a bronze layer.

This can be challenging for multiple reasons, as you must:

- Operate at scale, potentially ingesting millions of small files.
- Infer schema and JSON type.
- Handle bad records with incorrect JSON schema.
- Take care of schema evolution (for example, a new column in the customer table).

Auto Loader simplifies this ingestion, including schema inference and schema evolution, while scaling to millions of incoming files. Auto Loader is available in Python using `cloudFiles` and in SQL using the `SELECT * FROM STREAM read_files(...)` and can be used with a variety of formats (JSON, CSV, Apache Avro, etc.):

Defining the table as a streaming table guarantees that you only consume new incoming data. If you do not define it as a streaming table, it scans and ingests all the available data. See [Streaming tables](<../streaming_tables.md>) for more information.

1. To ingest the incoming CDC data using Auto Loader, copy and paste the following code into the code file that was created with your pipeline (called `my_transformation.py` or `my_transformation.sql`). You can use Python or SQL, based on the language you chose when creating the pipeline. Be sure to replace the `<catalog>` and `<schema>` with the ones that you set up for the default for the pipeline.

   ### Python

   ```python
   from pyspark import pipelines as dp
   from pyspark.sql.functions import *

   # Replace with the catalog and schema name that
   # you are using:
   path = "/Volumes/<catalog>/<schema>/raw_data/customers"

   # Create the target bronze table
   dp.create_streaming_table("customers_cdc_bronze", comment="New customer data incrementally ingested from cloud object storage landing zone")

   # Create an Append Flow to ingest the raw data into the bronze table
   @dp.append_flow(
     target = "customers_cdc_bronze",
     name = "customers_bronze_ingest_flow"
   )
   def customers_bronze_ingest_flow():
     return (
         spark.readStream
             .format("cloudFiles")
             .option("cloudFiles.format", "json")
             .option("cloudFiles.inferColumnTypes", "true")
             .load(f"{path}")
     )
   ```

   ### SQL

   ```sql
   CREATE OR REFRESH STREAMING TABLE customers_cdc_bronze
   COMMENT "New customer data incrementally ingested from cloud object storage landing zone";

   CREATE FLOW customers_bronze_ingest_flow AS
   INSERT INTO customers_cdc_bronze BY NAME
     SELECT *
     FROM STREAM read_files(
       -- replace with the catalog/schema you are using:
       "/Volumes/<catalog>/<schema>/raw_data/customers",
       format => "json",
       inferColumnTypes => "true"
     )
   ```
2. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run file** or **Run pipeline** to start an update for the connected pipeline. With only one source file in your pipeline, these are functionally equivalent.

When the update completes, the editor is updated with information about your pipeline.

- The pipeline graph, also called the directed acyclic graph (DAG), in the sidebar to the right of your code, shows a single table, `customers_cdc_bronze`.
- A summary of the update is shown at the top of the pipeline asset browser.
- Details of the table that was generated are shown in the bottom pane, and you can browse data from the table by selecting it.

This is the raw bronze layer data imported from cloud storage. In the next step, clean the data to create a silver layer table.
