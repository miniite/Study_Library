---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/flow_examples/05_Example_Use_append_flow_processing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use flows in Lakeflow pipelines - Example: Use append flow processing instead of `UNION`

[← Example: Run a one-time data backfill](<04_Example_Run_a_one_time_data_backfi.md>) · [Example: Use `transformWithState` to monitor sensor heartbeats →](<06_Example_Use_transformWithState_to.md>) · section 5/6 of [Use flows in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Use flows in Lakeflow pipelines: create default and explicit flows, write to a streaming table from multiple sources, backfill data, and replace UNION queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples](https://learn.microsoft.com/en-us/azure/databricks/ldp/flow-examples); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Instead of using a query with a `UNION` clause, you can use append flow queries to combine multiple sources and write to a single streaming table. Using append flow queries instead of `UNION` allows you to append to a streaming table from multiple sources without running a [full refresh](<../updates/_index.md>).

The following Python example includes a query that combines multiple data sources with a `UNION` clause:

```python
@dp.create_table(name="raw_orders")
def unioned_raw_orders():
  raw_orders_us = (
    spark.readStream
      .format("cloudFiles")
      .option("cloudFiles.format", "csv")
      .load("/path/to/orders/us")
  )

  raw_orders_eu = (
    spark.readStream
      .format("cloudFiles")
      .option("cloudFiles.format", "csv")
      .load("/path/to/orders/eu")
  )

  return raw_orders_us.union(raw_orders_eu)
```

The following examples replace the `UNION` query with append flow queries:

### Python

```python
dp.create_streaming_table("raw_orders")

@dp.append_flow(target="raw_orders")
def raw_orders_us():
  return (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .load("/path/to/orders/us")
  )

@dp.append_flow(target="raw_orders")
def raw_orders_eu():
  return (
    spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .load("/path/to/orders/eu")
  )

# Additional flows can be added without the full refresh that a UNION query would require:
@dp.append_flow(target="raw_orders")
def raw_orders_apac():
  return spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .load("/path/to/orders/apac")
```

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE raw_orders;

CREATE FLOW
  raw_orders_us
AS INSERT INTO
  raw_orders BY NAME
SELECT * FROM
  STREAM read_files(
    "/path/to/orders/us",
    format => "csv"
  );

CREATE FLOW
  raw_orders_eu
AS INSERT INTO
  raw_orders BY NAME
SELECT * FROM
  STREAM read_files(
    "/path/to/orders/eu",
    format => "csv"
  );

-- Additional flows can be added without the full refresh that a UNION query would require:
CREATE FLOW
  raw_orders_apac
AS INSERT INTO
  raw_orders BY NAME
SELECT * FROM
  STREAM read_files(
    "/path/to/orders/apac",
    format => "csv"
  );
```
