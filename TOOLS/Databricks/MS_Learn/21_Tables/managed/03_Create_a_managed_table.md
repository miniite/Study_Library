---
id: "TOOLS/Databricks/MS_Learn/21_Tables/managed/03_Create_a_managed_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/managed"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog managed tables for Delta Lake and Apache Iceberg - Create a managed table

[← Access Databricks data using external systems](<02_Access_Databricks_data_using_exter.md>) · [Drop a managed table →](<04_Drop_a_managed_table.md>) · section 3/4 of [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Unity Catalog managed tables are the default table type in Azure Databricks, with automatic storage optimization, maintenance, and governed access for Delta Lake and Apache Iceberg clients.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/managed](https://learn.microsoft.com/en-us/azure/databricks/tables/managed); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a managed table, you must have:

- `USE SCHEMA` on the table's parent schema.
- `USE CATALOG` on the table's parent catalog.
- `CREATE TABLE` on the table's parent schema.

Use the following syntax to create an empty managed table. Replace the placeholder values:

- `<catalog-name>`: The name of the catalog that will contain the table.
- `<schema-name>`: The schema's name containing the table.
- `<table-name>`: A name for the table.
- `<column-specification>`: Each column's name and data type.

### SQL

```sql
-- Create a managed Delta table
CREATE TABLE <catalog-name>.<schema-name>.<table-name>
(
  <column-specification>
);

-- Create a managed table using Iceberg
CREATE TABLE <catalog-name>.<schema-name>.<table-name>
(
  <column-specification>
)
USING iceberg;
```

### Python

Create a managed Delta Lake table using `saveAsTable()`:

```python
from pyspark.sql.types import StructType, StructField, StringType

schema = StructType([StructField("<column-name>", StringType())])

spark.createDataFrame([], schema).write \
  .saveAsTable("<catalog-name>.<schema-name>.<table-name>")
```

Alternatively, use the [`DeltaTableBuilder`](https://docs.delta.io/latest/api/python/spark/index.html) API for Delta-specific options like generated columns and table properties:

```python
from delta.tables import DeltaTable

DeltaTable.create(spark) \
  .tableName("<catalog-name>.<schema-name>.<table-name>") \
  .addColumn("<column-name>", "<data-type>") \
  .property("<key>", "<value>") \
  .execute()
```

Create a managed table using Apache Iceberg:

```python
from pyspark.sql.types import StructType, StructField, StringType

schema = StructType([StructField("<column-name>", StringType())])

spark.createDataFrame([], schema).write \
  .format("iceberg") \
  .saveAsTable("<catalog-name>.<schema-name>.<table-name>")
```

To maintain performance on reads and writes, Azure Databricks periodically runs operations to optimize the metadata of managed tables using Apache Iceberg. This task is performed using serverless compute, which has `MODIFY` permissions on the table. This operation only writes to the table's metadata, and the compute only maintains permissions to the table for the duration of the job.

Note

To create an Apache Iceberg table, explicitly specify `USING iceberg`. Otherwise, Azure Databricks creates a Delta Lake table by default.

You can create managed tables from query results or DataFrame write operations. The following articles demonstrate some of the many patterns you can use to create a managed table on Azure Databricks:

- [CREATE TABLE [USING]](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-using)
- [CREATE TABLE LIKE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-table-like)
- [Create or modify a table using file upload](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table)

To create a copy of an existing managed table, use clone. Managed Delta Lake tables support deep and shallow cloning. Managed tables using Apache Iceberg support only deep cloning. See [Clone a table on Azure Databricks](<../clone_2e9b9b/_index.md>) and [Clone a managed table that uses Iceberg](<../clone.md>).
