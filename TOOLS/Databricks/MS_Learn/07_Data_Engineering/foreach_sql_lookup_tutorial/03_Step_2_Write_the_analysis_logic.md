---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/foreach_sql_lookup_tutorial/03_Step_2_Write_the_analysis_logic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use a control table to drive a For each job - Step 2: Write the analysis logic

[← Step 1: Create the control table](<02_Step_1_Create_the_control_table.md>) · [Step 3: Create the lookup query →](<04_Step_3_Create_the_lookup_query.md>) · section 3/6 of [Use a control table to drive a For each job](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Scale data ingestion across hundreds of sources using a metadata-driven control table with SQL and For each tasks in Lakeflow Jobs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial](https://learn.microsoft.com/en-us/azure/databricks/jobs/how-to/foreach-sql-lookup-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The nested task inside the `For each` task runs one time per row of the control table, receiving that row's `property_type` and `min_price` as parameters. You can write this logic as a notebook task or a SQL task. Choose based on your business logic:

- Use a **notebook task** when the per-iteration logic needs procedural code, multiple languages, or libraries (for example, a data science or machine learning step).
- Use a **SQL task** when the logic is a single query or transformation that you can express declaratively. A SQL task needs a SQL warehouse.

Both variants below produce the same result: for the segment being processed, the number of listings at or above its price floor and their average price.

### Notebook task

Create a new notebook at a path such as `/Workspace/Users/<username>/run_segment_analysis`. This notebook runs one time per iteration of the `For each` task, receiving a different segment each time.

Add the following code to the notebook:

```python
# Set default values so you can run the notebook on its own while developing.
# When the notebook runs inside a For each task, the job overrides these defaults.
dbutils.widgets.text("property_type", "Ski Resort", "Property type")
dbutils.widgets.text("min_price", "250", "Minimum price")

# Read the parameters passed by the For each task.
property_type = dbutils.widgets.get("property_type")
min_price = dbutils.widgets.get("min_price")

result = spark.sql(
    """
    SELECT :property_type AS property_type,
           COUNT(*) AS property_count,
           ROUND(AVG(base_price), 2) AS avg_price
    FROM samples.wanderbricks.properties
    WHERE property_type = :property_type
      AND base_price >= :min_price
    """,
    args={"property_type": property_type, "min_price": min_price},
)
display(result)
```

Note

Call `dbutils.widgets.text()` before `dbutils.widgets.get()`. If you call `get` first, running the notebook outside a job raises an `InputWidgetNotDefined` error.

### SQL task

A SQL task runs a saved query, so create and save the analysis query in the SQL editor now. You attach it to the nested task when you configure the `For each` task in Step 4.

1. In your Azure Databricks workspace, click ![Plus icon.](<../../_media/plusicon_83f045_936c65.svg>) **New** > ![Query icon.](<../../_media/queryicon_8fa8bb_c91d7f.svg>) **Query** to open the SQL editor.
2. Enter the following query. SQL tasks reference parameters with the `:param_name` syntax, so the query reads its segment and price floor from the `:property_type` and `:min_price` parameters:

   ```sql
   SELECT :property_type AS property_type,
          COUNT(*) AS property_count,
          ROUND(AVG(base_price), 2) AS avg_price
   FROM samples.wanderbricks.properties
   WHERE property_type = :property_type
     AND base_price >= :min_price;
   ```
3. Click the title `New Query <date>` in the tab heading of your SQL file, and give it the name `run_segment_analysis`. Then click **Save** to move it to a folder where you want to store it.

The `For each` task passes each iteration's values to the `:property_type` and `:min_price` named parameters at run time. Unlike notebook widgets, SQL named parameters do not support default values: if a parameter is not passed, the query fails with a parameter resolution error.
