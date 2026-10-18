---
id: "TOOLS/Databricks/MS_Learn/21_Tables/history/03_Time_travel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with table history - Time travel

[← Identify the type of `OPTIMIZE` operation](<02_Identify_the_type_of_OPTIMIZE_oper.md>) · [Restore a table to an earlier state →](<04_Restore_a_table_to_an_earlier_stat.md>) · section 3/5 of [Work with table history](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Audit every write to a Delta Lake or Apache Iceberg table with DESCRIBE HISTORY, query earlier versions with time travel, and restore a table to a past state.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/history](https://learn.microsoft.com/en-us/azure/databricks/tables/history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Time travel supports querying previous table versions based on timestamp or table version (as recorded in the transaction log). You can use time travel for applications such as the following:

- Re-creating analyses, reports, or outputs, such as the output of a machine learning model. This might be useful for debugging or auditing, especially in regulated industries.
- Writing complex temporal queries.
- Fixing mistakes in your data.
- Providing snapshot isolation for a set of queries for fast changing tables.

Note

In Databricks Runtime 18.0 and above, time travel queries are blocked if they request a version older than the `deletedFileRetentionDuration` table property (default 7 days). For Unity Catalog managed tables, this applies to Databricks Runtime 12.2 and above.

### Time travel syntax

You query a table with time travel by adding a clause after the table name specification.

- `timestamp_expression` can be any one of:
  - `'2018-10-18T22:15:12.013Z'`, that is, a string that can be cast to a timestamp
  - `cast('2018-10-18 13:36:32 CEST' as timestamp)`
  - `'2018-10-18'`, that is, a date string
  - `current_timestamp() - interval 12 hours`
  - `date_sub(current_date(), 1)`
  - Any other expression that is or can be cast to a timestamp
- `version` is a long value that can be obtained from the output of `DESCRIBE HISTORY table_spec`.

Neither `timestamp_expression` nor `version` can be subqueries.

Only date or timestamp strings are accepted. For example, `"2019-01-01"` and `"2019-01-01T00:00:00.000Z"`. See the following code for example syntax:

#### SQL

```sql
SELECT * FROM people10m TIMESTAMP AS OF '2018-10-18T22:15:12.013Z';
SELECT * FROM people10m VERSION AS OF 123;
```

#### Python

```python
df1 = spark.read.option("timestampAsOf", "2019-01-01").table("people10m")
df2 = spark.read.option("versionAsOf", 123).table("people10m")
```

You can also use the `@` syntax to specify the timestamp or version as part of the table name. The timestamp must be in `yyyyMMddHHmmssSSS` format. You can specify a version with `@v`. See the following code for example syntax:

#### SQL

```sql
-- Timestamp version
SELECT * FROM people10m@20190101000000000
-- Version number
SELECT * FROM people10m@v123
```

#### Python

```python
# Timestamp version
spark.read.table("people10m@20190101000000000")
# Version number
spark.read.table("people10m@v123")
```

### Configure data retention for time travel queries

To query a previous table version, you must retain *both* the log and the data files for that version:

- Data files are deleted when `VACUUM` runs against a table.
- Log files are removed automatically after checkpointing table versions.

To increase the data retention threshold for tables, you must configure the following table properties, replacing `<format>` with either `delta` or `iceberg`:

- `<format>.logRetentionDuration = "interval <interval>"`: controls how long the history for a table is kept. The default is `interval 30 days`.
  - In Databricks Runtime 18.0 and above, `logRetentionDuration` must be greater than or equal to `deletedFileRetentionDuration`. For Unity Catalog managed tables, this applies to Databricks Runtime 12.2 and above.
- `<format>.deletedFileRetentionDuration = "interval <interval>"`: determines the threshold `VACUUM` uses to remove data files no longer referenced in the current table version. The default is `interval 7 days`.

For example, to access 30 days of historical data, set `delta.deletedFileRetentionDuration = "interval 30 days"`, which matches the default setting for `delta.logRetentionDuration`.

Important

Increasing data retention threshold can cause your storage costs to go up, as more data files are maintained.

You can specify table properties during table creation or set them with an `ALTER TABLE` statement. See [Table properties reference](<../table_properties/_index.md>).

### Time travel examples

To fix accidental deletes to a table for the user `111`:

```sql
INSERT INTO my_table
  SELECT * FROM my_table TIMESTAMP AS OF date_sub(current_date(), 1)
  WHERE userId = 111
```

To fix accidental incorrect updates to a table:

```sql
MERGE INTO my_table target
  USING my_table TIMESTAMP AS OF date_sub(current_date(), 1) source
  ON source.userId = target.userId
  WHEN MATCHED THEN UPDATE SET *
```

To query the number of new customers added over the last week:

```sql
SELECT
(
  SELECT count(distinct userId)
  FROM my_table
)
-
(
  SELECT count(distinct userId)
  FROM my_table TIMESTAMP AS OF date_sub(current_date(), 7)
) AS new_customers
```

## Transaction log checkpoints

The transaction log records table versions as JSON files within the transaction log directory alongside table data.

To optimize checkpoint querying, table versions are aggregated to Parquet checkpoint files, which improves performance by preventing the need to read all JSON versions of table history. Users don't need to interact with checkpoints directly.

Azure Databricks optimizes checkpointing frequency for data size and workload. The checkpoint frequency is subject to change without notice.
