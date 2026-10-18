---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines/07_Step_5_Materialize_the_customers_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture - Step 5: Materialize the customers table with an AUTO CDC flow

[← Step 4: Cleanup and expectations to track data quality](<06_Step_4_Cleanup_and_expectations_to.md>) · [Step 6: Track update history with slowly changing dimension type 2 (SCD2) →](<08_Step_6_Track_update_history_with_s.md>) · section 7/10 of [Tutorial: Build an ETL pipeline using change data capture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Up to this point, the tables have just passed the CDC data along in each step. Now, create the `customers` table to both contain the most up-to-date view and to be a replica of the original table, not the list of CDC operations that created it.

This is nontrivial to implement manually. You must consider things like data deduplication to keep the most recent row.

However, pipelines solve these challenges with the `AUTO CDC` operation.

1. From the pipeline asset browser sidebar, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add** and **Transformation**.
2. Enter a **Name** and choose a language (Python or SQL) for the new source code file. You can again choose either language for this step, but use the correct code, below.
3. To process the CDC data using `AUTO CDC`, copy and paste the following code into the new file.

   ### Python

   ```python
   from pyspark import pipelines as dp
   from pyspark.sql.functions import *

   dp.create_streaming_table(name="customers", comment="Clean, materialized customers")

   dp.create_auto_cdc_flow(
     target="customers",  # The customer table being materialized
     source="customers_cdc_clean",  # the incoming CDC
     keys=["id"],  # what we'll be using to match the rows to upsert
     sequence_by=col("operation_date"),  # de-duplicate by operation date, getting the most recent value
     ignore_null_updates=False,
     apply_as_deletes=expr("operation = 'DELETE'"),  # DELETE condition
     except_column_list=["operation", "operation_date", "_rescued_data"],
   )
   ```

   ### SQL

   ```sql
   CREATE OR REFRESH STREAMING TABLE customers;

   CREATE FLOW customers_cdc_flow
   AS AUTO CDC INTO customers
   FROM stream(customers_cdc_clean)
   KEYS (id)
   APPLY AS DELETE WHEN
   operation = "DELETE"
   SEQUENCE BY operation_date
   COLUMNS * EXCEPT (operation, operation_date, _rescued_data)
   STORED AS SCD TYPE 1;
   ```
4. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run file** to start an update for the connected pipeline.

When the update is complete, you can see that your pipeline graph shows 3 tables, progressing from bronze to silver to gold.
