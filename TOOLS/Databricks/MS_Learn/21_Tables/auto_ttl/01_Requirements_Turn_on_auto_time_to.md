---
id: "TOOLS/Databricks/MS_Learn/21_Tables/auto_ttl/01_Requirements_Turn_on_auto_time_to"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic row deletion with auto time-to-live - Requirements + Turn on auto time-to-live

[← overview](<_index.md>) · [Data lifecycle →](<02_Data_lifecycle.md>) · section 1/4 of [Automatic row deletion with auto time-to-live](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use auto time-to-live to automatically delete rows from Unity Catalog managed tables after a configurable time period.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/auto-ttl); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- You must turn on predictive optimization. See [Predictive optimization for Unity Catalog managed tables](<../predictive_optimization/_index.md>).
  - Turning off predictive optimization on a table with auto time-to-live enabled prevents auto time-to-live from running.
- You must have `MODIFY` permissions on a table to set or delete an auto time-to-live policy. See [Basic table permissions](<../tables_concepts.md#basic-table-permissions>).
- Databricks Runtime 17.3 and above.
  - Databricks Runtime 17.2 and below can read and write to tables with auto time-to-live.

Turn on auto time-to-live differently depending on the source table:

### Delta Lake and Apache Iceberg managed tables

To set an auto time-to-live policy on a new table, specify a non-negative integer for `<expiration_days>` and a column with a type of `DATE`, `TIMESTAMP`, or `TIMESTAMP_NTZ` for `<time_column_name>`.

The time column supports nested fields, such as fields in a `STRUCT`. Specify the field path using dot notation, such as `payload.ts`.

To create a table with an auto time-to-live policy:

```sql
CREATE TABLE table_name DELETE ROWS <expiration_days> DAYS AFTER <time_column_name>;
```

To set an auto time-to-live policy on an existing table:

```sql
ALTER TABLE table_name DELETE ROWS <expiration_days> DAYS AFTER <time_column_name>;
```

For example, to delete rows 30 days after their `created_at` timestamp:

```sql
ALTER TABLE my_catalog.my_schema.my_table DELETE ROWS 30 DAYS AFTER created_at;
```

### Streaming tables with Lakeflow pipelines

To set an auto time-to-live policy on a new streaming table in a pipeline, specify two values. Provide a non-negative integer for `<expiration_days>` and a column of type `DATE`, `TIMESTAMP`, or `TIMESTAMP_NTZ` for `<time_column_name>`:

#### SQL

```sql
CREATE STREAMING TABLE table_name
DELETE ROWS <expiration_days> DAYS AFTER <time_column_name>
AS SELECT * FROM STREAM(source);
```

#### Python

```python
from pyspark import pipelines as dp

@dp.table(
  auto_ttl={"timestamp_column": <time_column_name>, "expire_in_days": <expiration_days>}
)
def function_name():
  return (query)
```

Altering a streaming table to use auto time-to-live using SQL is not supported. To modify auto time-to-live on an existing streaming table, update the pipeline code and republish.

### Streaming reads from tables with auto time-to-live

If you use Structured Streaming, Lakeflow pipelines, or streaming tables to read from a table with auto time-to-live enabled, set [`skipChangeCommits`](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#ignore-changes) on the streaming read. Auto time-to-live deletion operations appear as data changes. Without this setting, the streaming read fails when auto time-to-live deletes rows.

See the following examples:

#### Structured Streaming

```python
# Source table with auto time-to-live
spark.sql("ALTER TABLE source_table DELETE ROWS <expiration_days> DAYS AFTER <time_column_name>")

# Structured Streaming read
spark.readStream.format("delta").option("skipChangeCommits", "true").table("source_table")
```

#### Lakeflow pipelines

```python
from pyspark import pipelines as dp

# Source table with auto time-to-live
spark.sql("ALTER TABLE source_table DELETE ROWS <expiration_days> DAYS AFTER <time_column_name>")

# Lakeflow pipelines streaming read
@dp.table
def my_table():
  return spark.readStream.format("delta").option("skipChangeCommits", "true").table("source_table")
```

#### Streaming tables

```sql
-- Source table with auto time-to-live
ALTER TABLE source_table DELETE ROWS <expiration_days> DAYS AFTER <time_column_name>;

-- Lakeflow pipelines streaming read
CREATE OR REFRESH STREAMING TABLE my_table AS
SELECT * FROM STREAM(source_table) OPTIONS (skipChangeCommits);
```

## Verify auto time-to-live is enabled

Use `DESCRIBE TABLE EXTENDED` to confirm that auto time-to-live is configured. If the `autottl.expireInDays` and `autottl.timestampColumn` properties are set, auto time-to-live is enabled.

The auto time-to-live settings appear in the **Table Properties** row:

```sql
DESCRIBE TABLE EXTENDED table_name;
```

Alternatively, use `SHOW TBLPROPERTIES` to see the auto time-to-live properties:

```sql
SHOW TBLPROPERTIES table_name;
```

## Turn off auto time-to-live

To delete an auto time-to-live policy from a managed Delta Lake or Apache Iceberg table:

```sql
ALTER TABLE table_name DROP ROW DELETION;
```

To delete an auto time-to-live policy on a streaming table, set `auto_ttl` to `None` in the pipeline code and republish:

```python
from pyspark import pipelines as dp

@dp.table(
  auto_ttl=None
)
def function_name():
  return (query)
```
