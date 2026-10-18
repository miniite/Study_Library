---
id: "TOOLS/Databricks/MS_Learn/21_Tables/type_widening/02_Widen_types_with_automatic_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Type widening - Widen types with automatic schema evolution

[← Supported type changes](<01_Supported_type_changes.md>) · [Auto Loader →](<03_Auto_Loader.md>) · section 2/8 of [Type widening](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Delta Lake type widening on Azure Databricks allows you to change column data types to a wider type without rewriting data files, supporting manual and schema-evolution-driven type changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening](https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use schema evolution with type widening to update data types in target tables to match the type of incoming data.

Note

Without type widening enabled, schema evolution always attempts to downcast data to match column types in the target table. If you don't want to automatically widen data types in your target tables, you must turn off type widening before you run workloads with schema evolution enabled.

To use schema evolution to widen the data type of a column during ingestion, you must meet the following conditions:

- The write command runs with automatic schema evolution enabled.
- The target table has type widening enabled.
- The source column type is wider than the target column type.
- Type widening supports the type change.

Type mismatches that don't meet all of these conditions follow normal schema enforcement rules. See [Schema enforcement](<../schema_enforcement.md>).

### Example

The following examples demonstrate how type widening works with schema evolution.

#### Python

Create a target table with an `INT` column and a source table with a `BIGINT` column:

```python
spark.sql("CREATE TABLE target_table (id INT, data STRING) TBLPROPERTIES ('delta.enableTypeWidening' = 'true')")
spark.sql("CREATE TABLE source_table (id BIGINT, data STRING)")
```

Use `saveAsTable()` with schema evolution to automatically widen the `INT` column to `BIGINT` during an append:

```python
spark.table("source_table").write.mode("append").option("mergeSchema", "true").saveAsTable("target_table")
```

Use `MERGE INTO` with schema evolution:

```python
from delta.tables import DeltaTable

source_df = spark.table("source_table")
target_table = DeltaTable.forName(spark, "target_table")

(target_table.alias("target")
  .merge(source_df.alias("source"), "target.id = source.id")
  .withSchemaEvolution()
  .whenMatchedUpdateAll()
  .whenNotMatchedInsertAll()
  .execute()
)
```

#### Scala

Create a target table with an `INT` column and a source table with a `BIGINT` column:

```scala
spark.sql("CREATE TABLE target_table (id INT, data STRING) TBLPROPERTIES ('delta.enableTypeWidening' = 'true')")
spark.sql("CREATE TABLE source_table (id BIGINT, data STRING)")
```

Use `saveAsTable()` with schema evolution to automatically widen the `INT` column to `BIGINT` during an append:

```scala
spark.table("source_table").write.mode("append").option("mergeSchema", "true").saveAsTable("target_table")
```

Use `MERGE INTO` with schema evolution:

```scala
import io.delta.tables.DeltaTable

val sourceDf = spark.table("source_table")
val targetTable = DeltaTable.forName(spark, "target_table")

targetTable.alias("target")
  .merge(sourceDf.alias("source"), "target.id = source.id")
  .withSchemaEvolution()
  .whenMatched().updateAll()
  .whenNotMatched().insertAll()
  .execute()
```

#### SQL

Create a target table with an `INT` column and a source table with a `BIGINT` column:

```sql
CREATE TABLE target_table (id INT, data STRING) TBLPROPERTIES ('delta.enableTypeWidening' = 'true');
CREATE TABLE source_table (id BIGINT, data STRING);
```

Use `INSERT INTO` with schema evolution to automatically widen the `INT` column to `BIGINT` during an append:

```sql
INSERT WITH SCHEMA EVOLUTION INTO target_table SELECT * FROM source_table;
```

Use `MERGE INTO` with schema evolution:

```sql
MERGE WITH SCHEMA EVOLUTION INTO target_table
USING source_table
ON target_table.id = source_table.id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```
