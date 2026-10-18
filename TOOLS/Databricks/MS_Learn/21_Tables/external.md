---
id: "TOOLS/Databricks/MS_Learn/21_Tables/external"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/external"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with external tables

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/external)

<!-- explainer:start -->
> **From Microsoft Learn** - Unity Catalog external tables store data in cloud object storage you manage, with Unity Catalog governing access but not the data lifecycle. Use for existing data or formats incompatible with managed tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/external](https://learn.microsoft.com/en-us/azure/databricks/tables/external); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Unity Catalog, an external table stores its data files in cloud object storage within your cloud tenant. Unity Catalog continues to manage the table's metadata, ensuring full data governance across all queries. However, it doesn't manage the data's lifecycle, optimization, storage location, or layout.

When you define a Unity Catalog external table, you must specify a storage location. This location is an [external location](<../06_Data_guides/cloud_storage/_index.md>) registered in Unity Catalog. When you drop an external table, Unity Catalog removes the table metadata but does not delete the underlying data files.

This page focuses on Unity Catalog external tables. External tables in the legacy Hive metastore have different behaviors. See [Database objects in the legacy Hive metastore](<../06_Data_guides/hive_metastore/_index.md>).

## When to use external tables

Databricks recommends using external tables for the following use cases:

- You need to register a table backed by existing data that isn't compatible with Unity Catalog managed tables, such as JSON or Avro. See [File formats for external tables](#formats).
- You require direct access to the data from non-Databricks clients that don't support other external access patterns. Unity Catalog privileges are not enforced when users access data files from external systems. See [Access Databricks data using external systems](<../06_Data_guides/external_access.md>).

In most cases, Databricks recommends using [Unity Catalog managed tables](<managed/_index.md>) to take advantage of automatic table optimization, faster query performance, and reduced costs. To migrate external tables to managed tables, see [Convert external or foreign Delta Lake tables to Unity Catalog managed tables](<convert_to_managed/_index.md>).

Important

If you update external table metadata using a non-Databricks client or using path-based access from within Databricks, that metadata does not automatically sync state with Unity Catalog. Databricks recommends against such metadata updates, but if you do perform one, you must run `MSCK REPAIR TABLE <table-name> SYNC METADATA` to bring the schema in Unity Catalog up to date. See [REPAIR TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-repair-table).

## File formats for external tables

External tables can use the following file formats:

- DELTA
- CSV
- JSON
- AVRO
- PARQUET
- ORC
- TEXT

## Create an external table

You can create external tables using SQL commands or DataFrame write operations.

### Prerequisites

Before you create an external table, you must first configure an external location that grants access to your cloud storage.

For more information about configuring external locations, see [Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location](<../06_Data_guides/external_locations_adls/_index.md>).

To create an external table, you must meet the following permission requirements:

- The `CREATE EXTERNAL TABLE` privilege on an external location that grants access to the `LOCATION` accessed by the external table.
- The `USE CATALOG` permission on the table's parent catalog.
- The `USE SCHEMA` permission on the table's parent schema.
- The `CREATE TABLE` permission on the table's parent schema.

Note

When an S3 external location is associated with multiple metastores, avoid granting write access to tables that use that S3 location because writes from different metastores to the same external table can cause consistency issues. However, reading from the same S3 external location across multiple metastores is safe.

### Examples

Use one of the following examples in a notebook or the SQL query editor to create an external table.

In the following examples, replace the placeholder values:

- `<catalog>`: The name of the catalog that will contain the table.
- `<schema>`: The name of the schema that will contain the table.
- `<table-name>`: A name for the table.
- `<column-name>` and `<data-type>`: The name and data type for each column.
- `<bucket-path>`: The path to the cloud storage bucket where the table will be created.
- `<table-directory>`: A directory where the table will be created. Use a unique directory for each table.
- `<source-table>`: A table to use as the data source when creating a table from query results.

#### SQL

To create an external table in ADLS Gen2 with a defined schema, run the following:

```sql
CREATE TABLE <catalog>.<schema>.<table-name>
(
  <column-name> <data-type>
)
LOCATION 'abfss://<bucket-path>/<table-directory>';
```

To create an external table in ADLS Gen2 from query results, run the following:

```sql
CREATE TABLE <catalog>.<schema>.<table-name>
LOCATION 'abfss://<bucket-path>/<table-directory>'
AS SELECT * FROM <source-table>;
```

To create an external table in S3 with a defined schema, run the following:

```sql
CREATE TABLE <catalog>.<schema>.<table-name>
(
  <column-name> <data-type>
)
LOCATION 's3://<bucket-path>/<table-directory>';
```

To create an external table in S3 from query results, run the following:

```sql
CREATE TABLE <catalog>.<schema>.<table-name>
LOCATION 's3://<bucket-path>/<table-directory>'
AS SELECT * FROM <source-table>;
```

#### Python

To create an external table in ADLS Gen2 with a defined schema, run the following:

```python
from pyspark.sql.types import StructType, StructField, StringType

schema = StructType([StructField("<column-name>", <data-type>())])

spark.createDataFrame([], schema).write \
  .option("path", "abfss://<bucket-path>/<table-directory>") \
  .saveAsTable("<catalog>.<schema>.<table-name>")
```

To create an external table in ADLS Gen2 from a DataFrame, run the following:

```python
df.write \
  .option("path", "abfss://<bucket-path>/<table-directory>") \
  .saveAsTable("<catalog>.<schema>.<table-name>")
```

To create an external table in S3 with a defined schema, run the following:

```python
from pyspark.sql.types import StructType, StructField, StringType

schema = StructType([StructField("<column-name>", <data-type>())])

spark.createDataFrame([], schema).write \
  .option("path", "s3://<bucket-path>/<table-directory>") \
  .saveAsTable("<catalog>.<schema>.<table-name>")
```

To create an external table in S3 from a DataFrame, run the following:

```python
df.write \
  .option("path", "s3://<bucket-path>/<table-directory>") \
  .saveAsTable("<catalog>.<schema>.<table-name>")
```

For more information about table creation parameters, see [CREATE TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table).

The following SQL syntax options work with DataFrame operations:

- [CREATE TABLE [USING]](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-using)
- [CREATE TABLE LIKE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-like)

## Drop an external table

To drop a table you must be its owner or have the `MANAGE` privilege on the table. To drop an external table, run the following command:

### SQL

```sql
DROP TABLE IF EXISTS catalog_name.schema_name.table_name;
```

### Python

```python
spark.sql("DROP TABLE IF EXISTS catalog_name.schema_name.table_name")
```

Alternatively, in Databricks Runtime 18.2 and above, use `spark.catalog.dropTable()`:

```python
spark.catalog.dropTable("catalog_name.schema_name.table_name", ifExists=True)
```

Unity Catalog does not delete the underlying data in cloud storage when you drop an external table. You must directly delete the underlying data files if you need to remove data associated with the table.

## Example notebook: Create external tables

You can use the following example notebook to create a catalog, schema, and external table, and to manage permissions on them.

#### Create and manage an external table in Unity Catalog notebook

[Get notebook](https://docs.databricks.com/notebooks/source/unity-catalog-external-table-example-azure.html)
