---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines/09_Step_7_Create_a_materialized_view"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture - Step 7: Create a materialized view that tracks who has changed their information the most

[← Step 6: Track update history with slowly changing dimension type 2 (SCD2)](<08_Step_6_Track_update_history_with_s.md>) · [Step 8: Create a job to run the ETL pipeline →](<10_Step_8_Create_a_job_to_run_the_ETL.md>) · section 9/10 of [Tutorial: Build an ETL pipeline using change data capture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The table `customers_history` contains all historical changes a user has made to their information. Create a simple materialized view in the gold layer that keeps track of who has changed their information the most. This could be used for fraud detection analysis or user recommendations in a real-world scenario. Additionally, applying changes with SCD2 has already removed duplicates, so you can directly count the rows per user ID.

1. From the pipeline asset browser sidebar, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add** and **Transformation**.
2. Enter a **Name** and choose a language (Python or SQL) for the new source code file.
3. Copy and paste the following code into the new source file.

   ### Python

   ```python
   from pyspark import pipelines as dp
   from pyspark.sql.functions import *

   @dp.table(
     name = "customers_history_agg",
     comment = "Aggregated customer history"
   )
   def customers_history_agg():
     return (
       spark.read.table("customers_history")
         .groupBy("id")
         .agg(
             count_distinct("address").alias("address_count"),
             count_distinct("email").alias("email_count"),
             count_distinct("firstname").alias("firstname_count"),
             count_distinct("lastname").alias("lastname_count")
         )
     )
   ```

   ### SQL

   ```sql
   CREATE OR REPLACE MATERIALIZED VIEW customers_history_agg AS
   SELECT
     id,
     count(distinct address) as address_count,
     count(distinct email) AS email_count,
     count(distinct firstname) AS firstname_count,
     count(distinct lastname) AS lastname_count
   FROM customers_history
   GROUP BY id
   ```
4. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run file** to start an update for the connected pipeline.

After the update is complete, there is a new table in the pipeline graph that depends on the `customers_history` table, and you can view it in the bottom panel. Your pipeline is now complete. You can test it by performing a full **Run pipeline**. The only steps left are to schedule the pipeline to update regularly.
