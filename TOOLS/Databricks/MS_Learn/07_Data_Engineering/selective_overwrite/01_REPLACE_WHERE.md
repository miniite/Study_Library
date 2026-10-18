---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/selective_overwrite/01_REPLACE_WHERE"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Selectively overwrite data with Delta Lake - `REPLACE WHERE`

[← overview](<_index.md>) · [Dynamic data overwrites →](<02_Dynamic_data_overwrites.md>) · section 1/3 of [Selectively overwrite data with Delta Lake](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Use dynamic data overwrites, replaceWhere, dynamic partition overwrites for selective overwrites with Delta Lake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite](https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can selectively overwrite only the data that matches an arbitrary expression with `REPLACE WHERE`.

Important

To benefit from incremental refresh when running `REPLACE WHERE`, use REPLACE WHERE flows in Lakeflow pipelines. See [Batch processing with REPLACE WHERE flows](<../flows_replace_where/_index.md>).

`REPLACE WHERE` does not require the table to be partitioned on the columns in the predicate. The predicate is an arbitrary expression over the table's columns.

The following examples use an `events` table seeded with rows inside and outside January 2017, and a `replace_data` source that holds new January 2017 rows. To create them, run the following:

```sql
CREATE OR REPLACE TABLE main.default.events (
  event_id INT, start_date DATE, end_date DATE, payload STRING
);
INSERT INTO main.default.events VALUES
  (1, DATE '2017-01-05', DATE '2017-01-10', 'jan-original-a'),
  (2, DATE '2017-01-20', DATE '2017-01-25', 'jan-original-b'),
  (3, DATE '2017-02-05', DATE '2017-02-10', 'feb-unchanged');

CREATE OR REPLACE TABLE main.default.replace_data (
  event_id INT, start_date DATE, end_date DATE, payload STRING
);
INSERT INTO main.default.replace_data VALUES
  (10, DATE '2017-01-08', DATE '2017-01-12', 'jan-replacement-a'),
  (11, DATE '2017-01-15', DATE '2017-01-18', 'jan-replacement-b');
```

To atomically replace the January rows in `events` with the data in `replace_data`, run the following. The February row falls outside the predicate and is left unchanged:

### Python

```python
replace_data = spark.read.table("main.default.replace_data")

(replace_data.write
  .mode("overwrite")
  .option("replaceWhere", "start_date >= '2017-01-01' AND end_date <= '2017-01-31'")
  .saveAsTable("main.default.events")
)
```

### Scala

```scala
val replace_data = spark.read.table("main.default.replace_data")

replace_data.write
  .mode("overwrite")
  .option("replaceWhere", "start_date >= '2017-01-01' AND end_date <= '2017-01-31'")
  .saveAsTable("main.default.events")
```

### SQL

```sql
INSERT INTO TABLE main.default.events REPLACE WHERE start_date >= '2017-01-01' AND end_date <= '2017-01-31' SELECT * FROM main.default.replace_data
```

This sample code writes out the data in `replace_data`, validates that all rows match the predicate, and performs an atomic replacement using `overwrite` semantics. If any values in the operation fall outside the predicate, this operation fails with an error by default.

On classic compute, to change this behavior to `overwrite` values within the predicate range and `insert` records outside the specified range, remove the constraint check by setting `spark.databricks.delta.replaceWhere.constraintCheck.enabled` to `false`:

### Python

```python
spark.conf.set("spark.databricks.delta.replaceWhere.constraintCheck.enabled", False)
```

### Scala

```scala
spark.conf.set("spark.databricks.delta.replaceWhere.constraintCheck.enabled", false)
```

### SQL

```sql
SET spark.databricks.delta.replaceWhere.constraintCheck.enabled=false
```

Note

`REPLACE WHERE` accepts a `boolean_expression` with some restrictions. See [`INSERT`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-dml-insert-into) in the SQL language reference.

For empty source queries, `REPLACE WHERE` might delete table rows.

#### Legacy behavior

Legacy `replaceWhere` is only available on classic compute. See [Classic compute overview](<../../18_Compute/use_compute.md>).

If you use the legacy behavior of `replaceWhere`, queries overwrite data that matches a predicate only over partition columns. The following command would atomically replace the month January in the target table, which is partitioned by `date`, with the data in `df`:

##### Python

```python
(df.write
  .mode("overwrite")
  .option("replaceWhere", "birthDate >= '2017-01-01' AND birthDate <= '2017-01-31'")
  .saveAsTable("people10m")
)
```

##### Scala

```scala
df.write
  .mode("overwrite")
  .option("replaceWhere", "birthDate >= '2017-01-01' AND birthDate <= '2017-01-31'")
  .saveAsTable("people10m")
```

To use legacy behavior, set `spark.databricks.delta.replaceWhere.dataColumns.enabled` to `false`:

##### Python

```python
spark.conf.set("spark.databricks.delta.replaceWhere.dataColumns.enabled", False)
```

##### Scala

```scala
spark.conf.set("spark.databricks.delta.replaceWhere.dataColumns.enabled", false)
```

##### SQL

```sql
SET spark.databricks.delta.replaceWhere.dataColumns.enabled=false
```
