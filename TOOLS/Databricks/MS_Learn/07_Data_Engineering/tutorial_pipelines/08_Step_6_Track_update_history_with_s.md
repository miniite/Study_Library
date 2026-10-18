---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_pipelines/08_Step_6_Track_update_history_with_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Build an ETL pipeline using change data capture - Step 6: Track update history with slowly changing dimension type 2 (SCD2)

[← Step 5: Materialize the customers table with an AUTO CDC flow](<07_Step_5_Materialize_the_customers_t.md>) · [Step 7: Create a materialized view that tracks who has changed their information the most →](<09_Step_7_Create_a_materialized_view.md>) · section 8/10 of [Tutorial: Build an ETL pipeline using change data capture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Build an end-to-end ETL pipeline with Lakeflow pipelines: ingest CDC data with Auto Loader, apply data quality expectations, and upsert changes with AUTO CDC.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/tutorial-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

It's often required to create a table tracking all the changes resulting from `APPEND`, `UPDATE`, and `DELETE`:

- History: You want to keep a history of all the changes to your table.
- Traceability: You want to see which operation occurred.

### SCD2 with Lakeflow pipelines

Delta supports change data flow (CDF), and `table_change` can query table modifications in SQL and Python. However, CDF's main use case is to capture changes in a pipeline, not to create a full view of table changes from the beginning.

Things get especially complex to implement if you have out-of-order events. If you must sequence your changes by a timestamp and receive a modification that happened in the past, you must append a new entry in your SCD table and update the previous entries.

Lakeflow pipelines remove this complexity. You can create a separate table that contains all modifications from the beginning of time, which the pipeline maintains automatically. This table supports data layout optimizations such as liquid clustering and handles out-of-order records automatically based on `_sequence_by`. See [Use liquid clustering for tables](<../../21_Tables/clustering/_index.md>).

To create an SCD2 table, use the option `STORED AS SCD TYPE 2` in SQL or `stored_as_scd_type="2"` in Python.

Note

You can also limit which columns the feature tracks using the option: `TRACK HISTORY ON {columnList | EXCEPT(exceptColumnList)}`

1. From the pipeline asset browser sidebar, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **Add** and **Transformation**.
2. Enter a **Name** and choose a language (Python or SQL) for the new source code file.
3. Copy and paste the following code into the new file.

   #### Python

   ```python
   from pyspark import pipelines as dp
   from pyspark.sql.functions import *

   # create the table
   dp.create_streaming_table(
       name="customers_history", comment="Slowly Changing Dimension Type 2 for customers"
   )

   # store all changes as SCD2
   dp.create_auto_cdc_flow(
       target="customers_history",
       source="customers_cdc_clean",
       keys=["id"],
       sequence_by=col("operation_date"),
       ignore_null_updates=False,
       apply_as_deletes=expr("operation = 'DELETE'"),
       except_column_list=["operation", "operation_date", "_rescued_data"],
       stored_as_scd_type="2",
   )  # Enable SCD2 and store individual updates
   ```

   #### SQL

   ```sql
   CREATE OR REFRESH STREAMING TABLE customers_history;

   CREATE FLOW customers_history_cdc
   AS AUTO CDC INTO
     customers_history
   FROM stream(customers_cdc_clean)
   KEYS (id)
   APPLY AS DELETE WHEN
   operation = "DELETE"
   SEQUENCE BY operation_date
   COLUMNS * EXCEPT (operation, operation_date, _rescued_data)
   STORED AS SCD TYPE 2;
   ```
4. Click ![Play icon.](<../../_media/playicon_6b724f_217fde.svg>) **Run file** to start an update for the connected pipeline.

When the update is complete, the pipeline graph includes the new `customers_history` table, also dependent on the silver layer table, and the bottom panel shows the details for all 4 tables.
