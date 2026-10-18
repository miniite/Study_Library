---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/move_table/02_Move_a_table_between_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Move tables between pipelines - Move a table between pipelines

[← Requirements](<01_Requirements.md>) · [Limitations →](<03_Limitations.md>) · section 2/3 of [Move tables between pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Move a streaming table or materialized view between pipelines by reassigning its `pipelineId` to split, merge, or re-home tables across pipelines or workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table](https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following instructions describe how to move a streaming table or materialized view from one pipeline to another.

1. Stop the source pipeline if it is running. Wait for it to completely stop.
2. Remove the table’s definition from the source pipeline’s code and store it somewhere for future reference.

   Include any supporting queries or code that is needed for the pipeline to run correctly.
3. From a notebook or a SQL editor, run the following SQL command to reassign the table from the source pipeline to the destination pipeline:

   ```sql
   ALTER [MATERIALIZED VIEW | STREAMING TABLE | TABLE] <table-name>
     SET TBLPROPERTIES("pipelines.pipelineId"="<destination-pipeline-id>");
   ```

   Note that the SQL command must be run from the source pipeline's workspace.

   The command uses `ALTER MATERIALIZED VIEW` and `ALTER STREAMING TABLE` for Unity Catalog managed materialized views and streaming tables, respectively. To perform the same action on an Hive metastore table, use `ALTER TABLE`.

   For example, if you want to move a streaming table named `sales` to a pipeline with the ID `abcd1234-ef56-ab78-cd90-1234efab5678`, you would run the following command:

   ```sql
   ALTER STREAMING TABLE sales
     SET TBLPROPERTIES("pipelines.pipelineId"="abcd1234-ef56-ab78-cd90-1234efab5678");
   ```

   Note

   The `pipelineId` must be a valid pipeline identifier. The `null` value is not permitted.
4. Add the table’s definition to the destination pipeline’s code.

   Note

   If the catalog or target schema differ between the source and destination, copying the query exactly might not work. Partially qualified tables in the definition can resolve differently. You might need to update the definition while moving to fully qualify the table names.

   Note

   Remove or comment out any append once flows (in Python, queries with [append\_flow(once=True)](<../ldp_python_ref_append_flow.md>), in SQL, queries with [INSERT INTO ONCE](<../ldp_sql_ref_create_flow/_index.md>)) from the destination pipeline's code. For more details, see [Limitations](#move-limitations).

The move is complete. You can now run both the source and destination pipelines. The destination pipeline updates the table.

### Troubleshooting

The following table describes errors that could happen when moving a table between pipelines.

| Error | Description |
| --- | --- |
| `DESTINATION_PIPELINE_NOT_IN_DIRECT_PUBLISHING_MODE` | The source pipeline is in the default publish mode, and the destination uses the LIVE schema (legacy) mode. This is not supported. If the source uses the default publishing mode, then the destination must, as well. |
| `PIPELINE_TYPE_NOT_WORKSPACE_PIPELINE_TYPE` | Only moving tables between pipelines is supported. Moving standalone streaming tables and materialized views are not supported. |
| `DESTINATION_PIPELINE_NOT_FOUND` | The `pipelines.pipelineId` must be a valid pipeline. The `pipelineId` can't be null. |
| Table fails to update in the destination after the move. | To quickly mitigate in this case, move the table back to the source pipeline following the same instructions. |
| `PIPELINE_PERMISSION_DENIED_NOT_OWNER` | Both the source and destination pipelines must be owned by the user performing the move operation. |
| `TABLE_ALREADY_EXISTS` | The table listed in the error message already exists. This can happen if a backing table for the pipeline already exists. In this case, `DROP` the table listed in the error. |

### Example with multiple tables in a pipeline

Pipelines can contain more than one table. You can still move one table at a time between pipelines. In this scenario, there are three tables (`table_a`, `table_b`, `table_c`) that read from each other sequentially in the source pipeline. We want to move one table, `table_b`, to another pipeline.

Initial source pipeline code:

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col, sum

@dp.table
def table_a():
    return spark.read.table("source_table")

# Table to be moved to new pipeline:
@dp.table
def table_b():
    return (
        spark.read.table("table_a")
        .select(col("column1"), col("column2"))
    )

@dp.table
def table_c():
    return (
        spark.read.table("table_b")
        .groupBy(col("column1"))
        .agg(sum("column2").alias("sum_column2"))
    )
```

We move `table_b` to another pipeline by copying and removing the table definition from the source and updating `table_b`’s pipelineId.

First, pause any schedules and wait for updates to complete on both the source and target pipelines. Then modify the source pipeline to remove code for the table being moved. The updated source pipeline example code becomes:

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col, sum

@dp.table
def table_a():
    return spark.read.table("source_table")

# Removed, to be in new pipeline:
# @dp.table
# def table_b():
#     return (
#         spark.read.table("table_a")
#         .select(col("column1"), col("column2"))
#     )

@dp.table
def table_c():
    return (
        spark.read.table("table_b")
        .groupBy(col("column1"))
        .agg(sum("column2").alias("sum_column2"))
    )
```

Go to the SQL editor to run the `ALTER pipelineId` command.

```sql
ALTER MATERIALIZED VIEW table_b
  SET TBLPROPERTIES("pipelines.pipelineId"="<new-pipeline-id>");
```

Next, go to the destination pipeline and add the definition of `table_b`. If the default catalog and schema are the same in the pipeline settings, no code changes are required.

The target pipeline code:

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col

@dp.table(name="table_b")
def table_b():
    return (
        spark.read.table("table_a")
        .select(col("column1"), col("column2"))
    )
```

If the default catalog and schema differ in the pipeline settings, you must add in the fully qualified name using the pipeline’s catalog and schema.

For example, the target pipeline code could be:

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col

@dp.table(name="source_catalog.source_schema.table_b")
def table_b():
    return (
        spark.read.table("source_catalog.source_schema.table_a")
        .select(col("column1"), col("column2"))
    )
```

Run (or re-enable schedules) for both the source and target pipelines.

The pipelines are now disjoint. The query for `table_c` reads from `table_b` (now in the target pipeline) and `table_b` reads from `table_a` (in the source pipeline). When you do a triggered execution on the source pipeline `table_b` is not updated because it is no longer managed by the source pipeline. The source pipeline treats `table_b` as a table external to the pipeline. This is comparable to defining a materialized view reading from a Delta table in Unity Catalog that is not managed by the pipeline.
