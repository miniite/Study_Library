---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_watermark_tutorial/03_Step_2_Write_the_copy_notebook"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables incrementally with a For each task - Step 2: Write the copy notebook

[← Step 1: Create the watermark control table](<02_Step_1_Create_the_watermark_contro.md>) · [Step 4: Configure the watermark lookup task →](<04_Step_4_Configure_the_watermark_loo.md>) · section 3/7 of [Copy multiple tables incrementally with a For each task](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Incrementally copy data from multiple tables using a watermark control table and a For each task in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-watermark-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The notebook runs once per table iteration. It reads the watermark, filters the source, writes to the target, and advances the watermark.

Create a notebook at a path such as `/Workspace/Users/<username>/copy_incremental` and add the following code. Widget defaults let you run and test the notebook directly. When it runs inside the `For each` task, the job overrides them with each iteration's values, including the `catalog` and `schema` that locate the control table.

The code reads only the rows added since the last watermark and appends them to the target table, creating it if it doesn't exist. It then computes the high water mark of the rows it just wrote and advances the control table so the next run starts from there:

```python
from pyspark.sql.functions import max as spark_max

# Widget defaults let you run the notebook directly; the For each task overrides them per iteration
dbutils.widgets.text("catalog",          "main",                            "Catalog")
dbutils.widgets.text("schema",           "example_output",                  "Schema")
dbutils.widgets.text("source_table",     "samples.wanderbricks.users",      "Source table")
dbutils.widgets.text("target_table",     "main.example_output.users",       "Target table")
dbutils.widgets.text("watermark_column", "created_at",                      "Watermark column")
dbutils.widgets.text("last_watermark",   "1970-01-01",                      "Last watermark")

catalog          = dbutils.widgets.get("catalog")
schema           = dbutils.widgets.get("schema")
source_table     = dbutils.widgets.get("source_table")
target_table     = dbutils.widgets.get("target_table")
watermark_column = dbutils.widgets.get("watermark_column")
last_watermark   = dbutils.widgets.get("last_watermark")

# Read only rows newer than the last watermark. A strict > can skip rows that share the
# stored high-water timestamp; for insert-only sources with distinct timestamps this is safe.
new_rows = spark.table(source_table).filter(f"{watermark_column} > '{last_watermark}'")

row_count = new_rows.count()
print(f"Copying {row_count} new rows from {source_table}")

if row_count > 0:
    # Append the new rows, creating the target table on the first run
    new_rows.write.format("delta").mode("append").saveAsTable(target_table)

    # Compute the high-water mark from the rows just written
    new_watermark = new_rows.agg(spark_max(watermark_column)).collect()[0][0]

    # Advance the control table so the next run starts from here
    spark.sql(f"""
        UPDATE {catalog}.{schema}.watermarks
        SET last_watermark = CAST('{new_watermark}' AS TIMESTAMP)
        WHERE source_table = '{source_table}'
    """)

    print(f"Watermark for {source_table} advanced to {new_watermark}")
else:
    print(f"No new rows for {source_table}, watermark unchanged")
```

Note

This notebook uses `append` mode, which is suitable when the source contains only inserts, as `samples.wanderbricks.users` and `samples.wanderbricks.properties` do. If your source contains updates, watermark on the update timestamp and use a `MERGE` statement instead of `write.mode("append")` to upsert rows into the target table. See [Upsert into a Delta Lake table using merge](<../merge/_index.md>) for merge syntax.

## Step 3: Create the job

In your Azure Databricks workspace, click **Workflows** in the sidebar, then click **Create job**. Give the job a name such as `Incremental table copy`.
