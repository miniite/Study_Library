---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/selective_overwrite/02_Dynamic_data_overwrites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Selectively overwrite data with Delta Lake - Dynamic data overwrites

[← `REPLACE WHERE`](<01_REPLACE_WHERE.md>) · [Dynamic partition overwrites with `partitionOverwriteMode` (legacy) →](<03_Dynamic_partition_overwrites_with.md>) · section 2/3 of [Selectively overwrite data with Delta Lake](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Use dynamic data overwrites, replaceWhere, dynamic partition overwrites for selective overwrites with Delta Lake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite](https://learn.microsoft.com/en-us/azure/databricks/delta/selective-overwrite); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dynamic data overwrites selectively replace data that match the specified key columns or boolean expression, leaving all other data unchanged. Partitioned tables, unpartitioned tables, and tables with liquid clustering are all supported.

Dynamic partition overwrites are a subset of dynamic data overwrite behavior. Dynamic partition overwrites replace all the existing data in each partition for which the write will commit new data and leaves all other partitions unchanged. Only partitioned tables are supported.

### `REPLACE USING`

SQL supported in Databricks Runtime 16.3 and above. Python and Scala supported in Databricks Runtime 18.2 and above. For behavior differences in Databricks Runtime 16.3 to 17.1 see [Legacy behavior](#replace-using-legacy).

`REPLACE USING` enables compute-independent, atomic overwrite behavior that works on Databricks SQL warehouses, serverless compute, and classic compute. `REPLACE USING` doesn't require that you set a Spark session configuration.

`REPLACE USING` replaces rows when the specified columns compare equal under equality. All other data remains unchanged.

The following examples reset the `events` table and use a `source_data` source. To create them, run the following:

```sql
CREATE OR REPLACE TABLE main.default.events (
  event_id INT, start_date DATE, end_date DATE, payload STRING
);
INSERT INTO main.default.events VALUES
  (1, DATE '2017-01-05', DATE '2017-01-10', 'original-a'),
  (2, DATE '2017-01-20', DATE '2017-01-25', 'original-b'),
  (3, DATE '2017-02-05', DATE '2017-02-10', 'original-c');

CREATE OR REPLACE TABLE main.default.source_data (
  event_id INT, start_date DATE, end_date DATE, payload STRING
);
INSERT INTO main.default.source_data VALUES
  (1, DATE '2017-01-05', DATE '2017-01-11', 'replacement-a'),
  (4, DATE '2017-03-01', DATE '2017-03-02', 'new-d');
```

`REPLACE USING (event_id, start_date)` replaces the `events` row whose `event_id` and `start_date` match `source_data` (row 1), inserts the source row with a new key (row 4), and leaves the other rows unchanged. Use dynamic data overwrite with `REPLACE USING`:

#### Python

```python
sourceDataDF = spark.read.table("main.default.source_data")

(sourceDataDF.write
  .mode("overwrite")
  .option("replaceUsing", "event_id, start_date")
  .saveAsTable("main.default.events")
)
```

#### Scala

```scala
val sourceDataDF = spark.read.table("main.default.source_data")

sourceDataDF.write
  .mode("overwrite")
  .option("replaceUsing", "event_id, start_date")
  .saveAsTable("main.default.events")
```

#### SQL

```sql
INSERT INTO TABLE main.default.events
  REPLACE USING (event_id, start_date)
  SELECT * FROM main.default.source_data
```

For empty source queries, `REPLACE USING` does not delete any table rows.

For complex or NULL-safe matching conditions, use `REPLACE ON` instead. See [`REPLACE ON`](<_index.md>).

See [`INSERT`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-dml-insert-into) in the SQL language reference.

#### Legacy behavior

In Databricks Runtime 16.3 to 17.1, `REPLACE USING` uses legacy behavior and only allows dynamic partition overwrites, whereas Databricks Runtime 17.2 and above allows for dynamic data overwrites.

Keep the following constraints and behaviors in mind for `REPLACE USING` legacy behavior:

- You must specify the full set of the table's partition columns in the `USING` clause.
- Always validate that the data written touches only the expected partitions. A single row in the wrong partition can unintentionally overwrite the entire partition.

### `REPLACE ON`

SQL supported in Databricks Runtime 17.1 and above. Python and Scala supported in Databricks Runtime 18.2 and above.

`REPLACE ON` replaces rows when they match a user-defined condition, unlike `REPLACE USING`, which replaces rows when the specified columns compare equal under equality. Use `REPLACE ON` when you need matching logic that `REPLACE USING` does not support, such as treating `NULL` values as equal.

Optionally, use the `targetAlias` option to specify an alias for the target table and the `.as()` or `.alias()` APIs to specify an alias for the source data.

For SQL syntax, see [`INSERT`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-dml-insert-into).

The following examples reset the `events` table and `source_data` source, seeding a row with a `NULL` `start_date` in each to show NULL-safe matching. To create them, run the following:

```sql
CREATE OR REPLACE TABLE main.default.events (
  event_id INT, start_date DATE, end_date DATE, payload STRING
);
INSERT INTO main.default.events VALUES
  (1, DATE '2017-01-05', DATE '2017-01-10', 'original-a'),
  (2, NULL, DATE '2017-01-25', 'original-null-key'),
  (3, DATE '2017-02-05', DATE '2017-02-10', 'original-c');

CREATE OR REPLACE TABLE main.default.source_data (
  event_id INT, start_date DATE, end_date DATE, payload STRING
);
INSERT INTO main.default.source_data VALUES
  (1, DATE '2017-01-05', DATE '2017-01-11', 'replacement-a'),
  (2, NULL, DATE '2017-01-26', 'replacement-null-key');
```

Because `<=>` treats two `NULL` values as equal, the row with a `NULL` `start_date` (row 2) is matched and replaced, along with row 1. Row 3 has no matching source row and is left unchanged:

#### Python

```python
sourceDataDF = spark.read.table("main.default.source_data")

(sourceDataDF.alias("s")
  .write
  .mode("overwrite")
  .option("targetAlias", "t")
  .option("replaceOn", "s.event_id <=> t.event_id AND s.start_date <=> t.start_date")
  .saveAsTable("main.default.events")
)
```

#### Scala

```scala
val sourceDataDF = spark.read.table("main.default.source_data")

sourceDataDF.as("s")
  .write
  .mode("overwrite")
  .option("targetAlias", "t")
  .option("replaceOn", "s.event_id <=> t.event_id AND s.start_date <=> t.start_date")
  .saveAsTable("main.default.events")
```

#### SQL

```sql
INSERT INTO TABLE main.default.events AS t
  REPLACE ON (s.event_id <=> t.event_id AND s.start_date <=> t.start_date)
  (SELECT * FROM main.default.source_data) AS s
```

For empty source queries, `REPLACE ON` does not delete any table rows.
