---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_sql_lookup_tutorial/02_Step_1_Create_the_control_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a control table to drive a For each job - Step 1: Create the control table

[← How the control-table job works](<01_How_the_control_table_job_works.md>) · [Step 2: Write the analysis logic →](<03_Step_2_Write_the_analysis_logic.md>) · section 2/6 of [Use a control table to drive a For each job](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Scale data ingestion across hundreds of sources using a metadata-driven control table with SQL and For each tasks in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The control table is the source of truth for the list of segments your job processes. To change what the job does, you update this table, not the job.

Run the following SQL in a Azure Databricks notebook or the SQL editor. The first statement creates a schema to hold the control table, and the second creates the table with one row per property segment and the minimum listing price to include in that segment's analysis:

```sql
USE CATALOG <catalog-name>;

CREATE SCHEMA IF NOT EXISTS config;

CREATE OR REPLACE TABLE config.property_segments AS
SELECT * FROM VALUES
  ('Urban Year-Round', 150),
  ('Summer Getaway', 200),
  ('Ski Resort', 250)
AS t(property_type, min_price);
```

Replace `<catalog-name>` with a catalog you can create schemas in, such as your workspace catalog. Use the same catalog everywhere the tutorial references `config.property_segments`, including the lookup query in Step 3.

After this step, `config.property_segments` contains three rows, one per segment. Each row carries the two values the job passes to each iteration: the `property_type` to analyze and the `min_price` floor to filter on.
