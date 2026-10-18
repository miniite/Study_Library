---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flow_examples/04_Example_Run_a_one_time_data_backfi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use flows in Lakeflow pipelines - Example: Run a one-time data backfill

[← Example: Write to a streaming table from multiple Kafka topics](<03_Example_Write_to_a_streaming_table.md>) · [Example: Use append flow processing instead of `UNION` →](<05_Example_Use_append_flow_processing.md>) · section 4/6 of [Use flows in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Use flows in Lakeflow pipelines: create default and explicit flows, write to a streaming table from multiple sources, backfill data, and replace UNION queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples](https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you want to run a query to append data to an existing streaming table, use `append_flow`.

After appending a set of existing data, you have multiple options:

- If you want the query to append new data if it arrives in the backfill directory, leave the query in place.
- If you want this to be a one time backfill, and never run again, remove the query after running the pipeline once.
- If you want the query to run once, and only run again in cases where the data is being fully refreshed, set the `once` parameter to `True` on the append flow. In SQL, use `INSERT INTO ONCE`.

The following examples run a query to append historical data to a streaming table:

### Python

```python
from pyspark import pipelines as dp

@dp.table()
def csv_target():
  return (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format","csv")
    .load("path/to/sourceDir")
  )

@dp.append_flow(
  target = "csv_target",
  once = True)
def backfill():
  return (
    spark.read
    .format("cloudFiles")
    .option("cloudFiles.format","csv")
    .load("path/to/backfill/data/dir")
  )
```

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE csv_target
AS SELECT * FROM
  read_files(
    "path/to/sourceDir",
    "csv"
  );

CREATE FLOW
  backfill
AS INSERT INTO ONCE
  csv_target BY NAME
SELECT * FROM
  read_files(
    "path/to/backfill/data/dir",
    "csv"
  );
```

For a more in-depth example, see [Backfilling historical data with pipelines](<../flows_backfill/_index.md>).
