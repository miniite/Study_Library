---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines/06_Step_4_Cleanup_and_expectations_to"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture - Step 4: Cleanup and expectations to track data quality

[← Step 3: Incrementally ingest data with Auto Loader](<05_Step_3_Incrementally_ingest_data_w.md>) · [Step 5: Materialize the customers table with an AUTO CDC flow →](<07_Step_5_Materialize_the_customers_t.md>) · section 6/10 of [Tutorial: Build an ETL pipeline using change data capture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After the bronze layer is defined, create the silver layer by adding expectations to control data quality. Check the following conditions:

- ID must never be `null`.
- The CDC operation type must be valid.
- JSON must be read correctly by Auto Loader.

Rows that don't meet these conditions are dropped.

See [Manage data quality with pipeline expectations](<../expectations/_index.md>) for more information.

1. From the pipeline asset browser sidebar, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add**, then **Transformation**.
2. Enter a **Name** (for example, `customers_silver`) and choose a language (Python or SQL) for the source code file. The `.py` or `.sql` extension is appended based on your language choice. You can mix and match languages within a pipeline, so you can choose either one for this step.
3. To create a silver layer with a cleansed table and impose constraints, copy and paste the following code into the new file (choose Python or SQL based on the language of the file).

   ### Python

   ```python
   from pyspark import pipelines as dp
   from pyspark.sql.functions import *

   dp.create_streaming_table(
     name = "customers_cdc_clean",
     expect_all_or_drop = {"no_rescued_data": "_rescued_data IS NULL","valid_id": "id IS NOT NULL","valid_operation": "operation IN ('APPEND', 'DELETE', 'UPDATE')"}
     )

   @dp.append_flow(
     target = "customers_cdc_clean",
     name = "customers_cdc_clean_flow"
   )
   def customers_cdc_clean_flow():
     return (
         spark.readStream.table("customers_cdc_bronze")
             .select("address", "email", "id", "firstname", "lastname", "operation", "operation_date", "_rescued_data")
     )
   ```

   ### SQL

   ```sql
   CREATE OR REFRESH STREAMING TABLE customers_cdc_clean (
     CONSTRAINT no_rescued_data EXPECT (_rescued_data IS NULL) ON VIOLATION DROP ROW,
     CONSTRAINT valid_id EXPECT (id IS NOT NULL) ON VIOLATION DROP ROW,
     CONSTRAINT valid_operation EXPECT (operation IN ('APPEND', 'DELETE', 'UPDATE')) ON VIOLATION DROP ROW
   )
   COMMENT "New customer data incrementally ingested from cloud object storage landing zone";

   CREATE FLOW customers_cdc_clean_flow AS
   INSERT INTO customers_cdc_clean BY NAME
   SELECT * FROM STREAM customers_cdc_bronze;
   ```
4. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run file** or **Run pipeline** to start an update for the connected pipeline.

   Because there are now two source files, these do not do the same thing, but in this case, the output is the same.

   - **Run pipeline** runs your entire pipeline, including the code from step 3. If your input data were being updated, this would pull in any changes from that source to your bronze layer. This does not run the code from the data setup step, because that is in the explorations folder, and not part of the source for your pipeline.
   - **Run file** runs only the current source file. In this case, without your input data being updated, this generates the silver data from the cached bronze table. It would be useful to run just this file for faster iteration when creating or editing your pipeline code.

When the update completes, you can see that the pipeline graph now shows two tables (with the silver layer depending on the bronze layer), and the bottom panel shows details for both tables. The top of the pipeline asset browser now shows multiple runs' times, but only details for the most recent run.

Next, create your final gold layer version of the `customers` table.
