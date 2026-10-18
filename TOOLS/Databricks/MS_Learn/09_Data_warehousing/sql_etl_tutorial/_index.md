---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/sql_etl_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ETL in Databricks SQL

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Build an incremental ETL pipeline in Databricks SQL using streaming tables, AUTO CDC, and materialized views.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial](https://learn.microsoft.com/en-us/azure/databricks/sql/get-started/sql-etl-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When dealing with large amounts of data, you need a pipeline that can process only the new and changed records instead of reprocessing the entire dataset. This is called incremental ETL. In Databricks SQL, you can build incremental ETL pipelines using streaming tables and materialized views, without writing procedural code or scheduling manual refreshes.

This tutorial walks you through a common pattern: tracking product changes over time. You create a source table, capture change events, build a dimension table that preserves the full history of each product, maintain a fact table that incrementally overwrites recent records, and add an aggregate reporting layer on top. You use `AUTO CDC` for the dimension table and a REPLACE WHERE flow for the fact table.

The key feature in this tutorial is [`AUTO CDC`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-streaming-table-auto-cdc). In a traditional warehouse, you would write complex `MERGE INTO` statements to reconcile insert, update, and delete events into a target table. This approach is error-prone, especially when events arrive out of order. `AUTO CDC` handles this for you. You declare the business key, the sequencing column, and whether you want SCD Type 1 (latest value only) or SCD Type 2 (full history), and Azure Databricks applies the correct merge logic automatically. For an overview of CDC, see [The AUTO CDC APIs: Simplify change data capture with pipelines](<../../07_Data_Engineering/cdc/_index.md>).

By the end of this tutorial, you will have:

1. Created a source table that tracks changes with Change Data Feed.
2. Inspected the raw change data to understand the CDC event stream.
3. Used `AUTO CDC` to build an SCD Type 2 dimension table from those events.
4. Processed delete events incrementally through the pipeline.
5. Built a fact table that incrementally overwrites recent rows with a REPLACE WHERE flow.
6. Created a materialized view that incrementally maintains an aggregate report.
7. Configured `SCHEDULE REFRESH EVERY 1 DAY` so changes propagate automatically through the pipeline.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 2: Create a source table and load data](<02_Step_2_Create_a_source_table_and_l.md>)
3. [Step 3: Query the change data feed](<03_Step_3_Query_the_change_data_feed.md>)
4. [Step 4: Build an SCD Type 2 dimension with `AUTO CDC`](<04_Step_4_Build_an_SCD_Type_2_dimensi.md>)
5. [Step 5: Process deletes through the pipeline](<05_Step_5_Process_deletes_through_the.md>)
6. [Step 6: Build a fact table with a REPLACE WHERE flow](<06_Step_6_Build_a_fact_table_with_a_R.md>)
7. [Step 7: Create an aggregate materialized view](<07_Step_7_Create_an_aggregate_materia.md>)
8. [Step 8: Verify the end-to-end cascade](<08_Step_8_Verify_the_end_to_end_casca.md>)
