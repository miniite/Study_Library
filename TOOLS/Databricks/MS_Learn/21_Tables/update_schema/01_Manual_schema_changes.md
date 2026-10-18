---
id: "TOOLS/Databricks/MS_Learn/21_Tables/update_schema/01_Manual_schema_changes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/update-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update table schemas with schema evolution - Manual schema changes

[← overview](<_index.md>) · [Enable schema evolution →](<02_Enable_schema_evolution.md>) · section 1/3 of [Update table schemas with schema evolution](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Azure Databricks supports explicit DDL and automatic schema evolution to add, rename, reorder, drop, or change columns in Delta Lake and Apache Iceberg tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/update-schema](https://learn.microsoft.com/en-us/azure/databricks/tables/update-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use `ALTER TABLE` statements to explicitly change a table's schema without writing new data.

### Add columns

Use `ALTER TABLE ... ADD COLUMNS` to add one or more columns to an existing table, optionally specifying position and a comment:

```sql
ALTER TABLE table_name ADD COLUMNS (col_name data_type [COMMENT col_comment] [FIRST|AFTER colA_name], ...)
```

By default, nullability is `true`.

#### Example: Add nested fields

To add a column to a nested field, use:

```sql
ALTER TABLE table_name ADD COLUMNS (col_name.nested_col_name data_type [COMMENT col_comment] [FIRST|AFTER colA_name], ...)
```

For example, if you have a table with this schema:

```
- root
| - colA
| - colB
| +-field1
| +-field2
```

After running `ALTER TABLE boxes ADD COLUMNS (colB.nested STRING AFTER field1)`, the schema changes to:

```
- root
| - colA
| - colB
| +-field1
| +-nested
| +-field2
```

To add a field to a struct nested inside an `ARRAY` or `MAP`, use one of these special properties in the column path:

- `element` for the element of an `ARRAY`
- `key` for the key of a `MAP`
- `value` for the value of a `MAP`

For example, the following statements each add a `z` field to a struct nested inside `points`, depending on its type:

```sql
-- points is ARRAY<STRUCT<x: DOUBLE, y: DOUBLE>>
ALTER TABLE my_table ADD COLUMNS (points.element.z DOUBLE);

-- points is MAP<STRUCT<x: DOUBLE, y: DOUBLE>, BIGINT>
ALTER TABLE my_table ADD COLUMNS (points.key.z DOUBLE);

-- points is MAP<STRING, STRUCT<x: DOUBLE, y: DOUBLE>>
ALTER TABLE my_table ADD COLUMNS (points.value.z DOUBLE);
```

### Change column comments and ordering

Use `ALTER TABLE ... ALTER COLUMN` to update a column's comment or reorder it relative to other columns:

```sql
ALTER TABLE table_name ALTER [COLUMN] col_name (COMMENT col_comment | FIRST | AFTER colA_name)
```

#### Example: Change nested fields

To change a column in a nested field, use:

```sql
ALTER TABLE table_name ALTER [COLUMN] col_name.nested_col_name (COMMENT col_comment | FIRST | AFTER colA_name)
```

For example, if you have a table with this schema:

```
- root
| - colA
| - colB
| +-field1
| +-field2
```

After running `ALTER TABLE boxes ALTER COLUMN colB.field2 FIRST`, the schema changes to:

```
- root
| - colA
| - colB
| +-field2
| +-field1
```

### Replace columns

Use `ALTER TABLE ... REPLACE COLUMNS` to redefine the full column list of a table, including adding, removing, reordering, or renaming columns in a single operation:

```sql
ALTER TABLE table_name REPLACE COLUMNS (col_name1 col_type1 [COMMENT col_comment1], ...)
```

#### Example: Replace nested fields

For example, when running the following DDL:

```sql
ALTER TABLE boxes REPLACE COLUMNS (colC STRING, colB STRUCT<field2:STRING, nested:STRING, field1:STRING>, colA STRING)
```

If you have a table with this schema:

```
- root
| - colA
| - colB
| +-field1
| +-field2
```

The schema changes to:

```
- root
| - colC
| - colB
| +-field2
| +-nested
| +-field1
| - colA
```

### Rename columns

To rename columns without rewriting any of the columns' existing data, you must enable column mapping for the table. See [Rename and drop columns with Delta Lake column mapping](<../column_mapping.md>).

To rename a column:

```sql
ALTER TABLE table_name RENAME COLUMN old_col_name TO new_col_name
```

#### Example: Rename nested fields

To rename a nested field:

```sql
ALTER TABLE table_name RENAME COLUMN col_name.old_nested_field TO new_nested_field
```

For example, when you run the following command:

```sql
ALTER TABLE boxes RENAME COLUMN colB.field1 TO field001
```

If you have a table with this schema:

```
- root
| - colA
| - colB
| +-field1
| +-field2
```

The schema changes to:

```
- root
| - colA
| - colB
| +-field001
| +-field2
```

See [Rename and drop columns with Delta Lake column mapping](<../column_mapping.md>).

### Drop columns

To drop columns as a metadata-only operation without rewriting any data files, you must enable column mapping for the table. See [Rename and drop columns with Delta Lake column mapping](<../column_mapping.md>).

Note

Dropping a column from metadata does not delete the underlying data for the column in files. To purge the dropped column data:

- Use [REORG TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-reorg-table) to rewrite files.
- Then use [VACUUM](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-vacuum) to physically delete the files that contain the dropped column data.

To drop a column:

```sql
ALTER TABLE table_name DROP COLUMN col_name
```

To drop multiple columns:

```sql
ALTER TABLE table_name DROP COLUMNS (col_name_1, col_name_2)
```

### Change column type or name

You can change a column's type or name or drop a column by rewriting the table. To do this, use the `overwriteSchema` option.

The following example shows changing a column type:

```python
(spark.read.table(...)
  .withColumn("birthDate", col("birthDate").cast("date"))
  .write
  .mode("overwrite")
  .option("overwriteSchema", "true")
  .saveAsTable(...)
)
```

The following example shows changing a column name:

```python
(spark.read.table(...)
  .withColumnRenamed("dateOfBirth", "birthDate")
  .write
  .mode("overwrite")
  .option("overwriteSchema", "true")
  .saveAsTable(...)
)
```
