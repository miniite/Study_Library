---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_watermark_tutorial/02_Step_1_Create_the_watermark_contro"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables incrementally with a For each task - Step 1: Create the watermark control table

[← How the incremental copy job works](<01_How_the_incremental_copy_job_works.md>) · [Step 2: Write the copy notebook →](<03_Step_2_Write_the_copy_notebook.md>) · section 2/7 of [Copy multiple tables incrementally with a For each task](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Incrementally copy data from multiple tables using a watermark control table and a For each task in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The watermark control table is the source of truth for which tables to process and how far each table has been copied. Each row represents one source table.

Run the following SQL to create the control table and register two source tables. The example registers `samples.wanderbricks.users` and `samples.wanderbricks.properties`, copying each into a target table in your own schema. The `catalog` and `schema` variables set both the control table's location and the target table names:

```sql
DECLARE OR REPLACE VARIABLE catalog STRING DEFAULT 'main';
DECLARE OR REPLACE VARIABLE schema  STRING DEFAULT 'example_output';

CREATE SCHEMA IF NOT EXISTS IDENTIFIER(catalog || '.' || schema);

CREATE OR REPLACE TABLE IDENTIFIER(catalog || '.' || schema || '.watermarks') (
  source_table      STRING NOT NULL,
  target_table      STRING NOT NULL,
  watermark_column  STRING NOT NULL,
  last_watermark    TIMESTAMP NOT NULL
);

INSERT INTO IDENTIFIER(catalog || '.' || schema || '.watermarks') VALUES
  ('samples.wanderbricks.users',      catalog || '.' || schema || '.users',      'created_at', '1970-01-01'),
  ('samples.wanderbricks.properties', catalog || '.' || schema || '.properties', 'created_at', '1970-01-01');
```

Both source tables use `created_at` as the watermark column. This is an insert-time timestamp that only ever increases as new rows arrive. Setting `last_watermark` to `1970-01-01` on the first run causes the notebook to copy all existing rows. This acts as an initial full load. Subsequent runs copy only rows added after the previous run.

Note

Recreating the control table resets each `last_watermark` to `1970-01-01`, but it does not clear the target tables. If you rerun this step and then run the job again, the notebook treats both sources as never-copied and appends every historical row a second time. To start over cleanly, drop the target tables when you recreate the control table.
